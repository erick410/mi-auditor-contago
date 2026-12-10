<template>
    <div class="q-pa-md solicitudes-sat">
        <!-- ENCABEZADO: AÑO, ACTUALIZAR Y SOLICITAR -->
        <div class="row items-center q-col-gutter-sm q-mb-md">
            <div class="col-12 col-md">
                <div class="text-h6">Controles volumétricos del SAT</div>
                <div class="text-caption text-grey-7">
                    Solicita la descarga de los reportes enviados al SAT. Cuando la solicitud queda lista, el mensual se lee y se
                    guardan sus datos generales en el histórico (lo mismo que al cargarlo en el visor).
                </div>
            </div>
            <div class="col-12 col-md-auto row items-center q-gutter-sm">
                <q-select outlined dense v-model="anio" :options="anios" label="Año" style="width:100px" @input="Cargar" />
                <q-btn flat round color="grey-8" icon="mdi-refresh" :loading="cargando" @click="Cargar">
                    <q-tooltip content-style="font-size: 13px">Recargar</q-tooltip>
                </q-btn>
                <q-btn push no-caps color="red-8" icon="mdi-cloud-download-outline"
                    :label="seleccion.length ? 'Solicitar ' + seleccion.length + ' mes(es)' : 'Solicitar meses'"
                    :disable="!seleccion.length" :loading="solicitando" @click="Solicitar(seleccion.filter(f => PuedeSolicitar(f)).map(f => f.mes))" />
            </div>
        </div>

        <!-- RESUMEN -->
        <div class="row q-gutter-sm q-mb-sm">
            <q-chip dense color="blue-1" text-color="blue-10" icon="mdi-progress-clock">{{ conteo.procesando }} en proceso</q-chip>
            <q-chip dense color="green-1" text-color="green-10" icon="mdi-check-circle-outline">{{ conteo.listas }} listas</q-chip>
            <q-chip dense color="teal-1" text-color="teal-10" icon="mdi-database-check-outline">{{ conteo.guardados }} meses guardados</q-chip>
            <q-chip v-if="conteo.pendientes" dense color="orange-1" text-color="orange-10" icon="mdi-alert-outline">
                {{ conteo.pendientes }} listas sin guardar
            </q-chip>
            <q-space />
            <span v-if="sondeo" class="text-caption text-grey-7 self-center">
                <q-spinner-dots color="blue-8" size="18px" /> Revisando solicitudes en proceso cada {{ segundosSondeo }} s
            </span>
        </div>

        <!-- TABLA DE MESES -->
        <q-table flat bordered dense :data="meses" :columns="columns" row-key="mes" :pagination="{ rowsPerPage: 12 }"
            hide-bottom selection="multiple" :selected.sync="seleccion" :loading="cargando">
            <template v-slot:header-selection="scope">
                <q-checkbox v-model="scope.selected" dense />
            </template>
            <template v-slot:body="props">
                <q-tr :props="props">
                    <q-td auto-width>
                        <q-checkbox v-if="PuedeSolicitar(props.row)" v-model="props.selected" dense />
                    </q-td>

                    <q-td key="mes" :props="props" class="text-weight-medium">{{ props.row.nombreMes }}</q-td>

                    <!-- SOLICITUD -->
                    <q-td key="solicitud" :props="props">
                        <template v-if="props.row.solicitud">
                            <q-chip dense square :color="ColorStatus(props.row.solicitud.status)" text-color="white"
                                :icon="props.row.solicitud.status === 'procesando' ? 'mdi-progress-clock' : undefined">
                                {{ TextoStatus(props.row.solicitud.status) }}
                            </q-chip>
                            <div class="text-caption text-grey-7">
                                {{ FechaHora(props.row.solicitud.creadaEn) }}
                                <span v-if="props.row.totalSolicitudes > 1"> · {{ props.row.totalSolicitudes }} solicitudes</span>
                            </div>
                            <q-tooltip content-style="font-size: 12px">Job {{ props.row.solicitud.jobId }}</q-tooltip>
                        </template>
                        <span v-else class="text-grey-5">Sin solicitud</span>
                    </q-td>

                    <!-- DOCUMENTOS DEL SAT -->
                    <q-td key="documentos" :props="props">
                        <template v-if="props.row.solicitud && props.row.solicitud.documentos && props.row.solicitud.documentos.length">
                            <div v-for="d in props.row.solicitud.documentos" :key="d.folio" class="text-caption">
                                <q-icon :name="d.entregado ? 'mdi-check' : 'mdi-close'" :color="d.entregado ? 'green-8' : 'red-8'" />
                                <span class="vc-mono">{{ d.folio }}</span> · {{ d.estatus }}
                            </div>
                        </template>
                        <span v-else class="text-grey-5">—</span>
                    </q-td>

                    <!-- ARCHIVOS -->
                    <q-td key="archivos" :props="props">
                        <template v-if="props.row.solicitud && props.row.solicitud.archivos && props.row.solicitud.archivos.length">
                            <q-chip dense size="sm" color="grey-3" text-color="grey-9">{{ Cuenta(props.row, 'M_') }} mensual</q-chip>
                            <q-chip dense size="sm" color="grey-3" text-color="grey-9">{{ Cuenta(props.row, 'D_') }} diarios</q-chip>
                            <q-tooltip content-style="font-size: 12px">
                                <div v-for="a in props.row.solicitud.archivos" :key="a" class="vc-mono">{{ a }}</div>
                            </q-tooltip>
                        </template>
                        <span v-else class="text-grey-5">—</span>
                        <div v-if="props.row.solicitud && props.row.solicitud.alertas && props.row.solicitud.alertas.length" class="text-caption text-orange-9">
                            <q-icon name="mdi-alert-outline" /> {{ props.row.solicitud.alertas.length }} alerta(s)
                            <q-tooltip content-style="font-size: 12px">
                                <div v-for="(a, i) in props.row.solicitud.alertas" :key="i">{{ a }}</div>
                            </q-tooltip>
                        </div>
                        <div v-if="props.row.solicitud && props.row.solicitud.error" class="text-caption text-red-8">
                            <q-icon name="mdi-alert-circle-outline" /> {{ props.row.solicitud.error }}
                        </div>
                    </q-td>

                    <!-- DISPONIBILIDAD DEL ZIP -->
                    <q-td key="expira" :props="props">
                        <template v-if="props.row.solicitud && props.row.solicitud.rutaZip">
                            <q-chip dense size="sm" color="teal-1" text-color="teal-10" icon="mdi-harddisk">En servidor</q-chip>
                        </template>
                        <template v-else-if="props.row.solicitud && props.row.solicitud.archivosExpiran">
                            <span :class="Expirado(props.row.solicitud) ? 'text-red-8' : 'text-grey-8'" class="text-caption">
                                {{ Expirado(props.row.solicitud) ? 'Expiró' : 'Hasta' }} {{ Fecha(props.row.solicitud.archivosExpiran) }}
                            </span>
                        </template>
                        <span v-else class="text-grey-5">—</span>
                    </q-td>

                    <!-- HISTÓRICO -->
                    <q-td key="guardado" :props="props">
                        <template v-if="props.row.productos">
                            <q-chip dense square color="teal-7" text-color="white" icon="mdi-database-check-outline">Guardado</q-chip>
                            <div class="text-caption text-grey-7">
                                {{ props.row.instalaciones.join(', ') }} · {{ props.row.productos }} prod.
                                <br>{{ FechaHora(props.row.guardadoEn) }} · {{ props.row.fuente === 'SAT' ? 'del SAT' : 'del visor' }}
                                <span v-if="props.row.formato"> ({{ props.row.formato }})</span>
                            </div>
                        </template>
                        <span v-else class="text-grey-5">Sin guardar</span>
                    </q-td>

                    <!-- ACCIONES -->
                    <q-td key="acciones" :props="props" class="text-right no-wrap">
                        <q-btn v-if="props.row.solicitud && props.row.solicitud.status === 'procesando'" flat round dense color="blue-8"
                            icon="mdi-refresh" :loading="ocupado[props.row.mes] === 'consultar'" @click="Consultar(props.row)">
                            <q-tooltip content-style="font-size: 13px">Consultar estado</q-tooltip>
                        </q-btn>
                        <q-btn v-if="PuedeProcesar(props.row)" flat round dense color="teal-8" icon="mdi-database-arrow-down-outline"
                            :loading="ocupado[props.row.mes] === 'procesar'" @click="Procesar(props.row, true)">
                            <q-tooltip content-style="font-size: 13px">{{ props.row.productos ? 'Volver a guardar en el histórico' : 'Guardar en el histórico' }}</q-tooltip>
                        </q-btn>
                        <q-btn v-if="PuedeProcesar(props.row)" flat round dense color="grey-8" icon="mdi-eye-outline"
                            :loading="ocupado[props.row.mes] === 'ver'" @click="Ver(props.row)">
                            <q-tooltip content-style="font-size: 13px">Ver en el visor</q-tooltip>
                        </q-btn>
                        <q-btn v-if="PuedeProcesar(props.row)" flat round dense color="green-10" icon="mdi-folder-zip-outline"
                            :loading="ocupado[props.row.mes] === 'zip'" @click="DescargarZip(props.row)">
                            <q-tooltip content-style="font-size: 13px">Descargar ZIP</q-tooltip>
                        </q-btn>
                        <q-btn v-if="PuedeSolicitar(props.row)" flat round dense color="red-8" icon="mdi-cloud-download-outline"
                            :loading="solicitando && solicitandoMes === props.row.mes" @click="Solicitar([props.row.mes])">
                            <q-tooltip content-style="font-size: 13px">{{ props.row.solicitud ? 'Volver a solicitar' : 'Solicitar' }}</q-tooltip>
                        </q-btn>
                    </q-td>
                </q-tr>
            </template>
        </q-table>

        <div class="text-caption text-grey-7 q-mt-sm">
            Solo se guardan en el histórico los reportes mensuales (M_). Los diarios (D_) quedan en el ZIP.
            Un mes ya guardado no se vuelve a guardar solo; usa el botón de guardar para reemplazarlo con lo descargado del SAT.
        </div>

        <!-- VISOR -->
        <q-dialog v-model="dialogVisor" maximized transition-show="slide-up" transition-hide="slide-down">
            <q-card>
                <q-bar class="bg-grey-9 text-white">
                    <q-icon name="mdi-gas-station" />
                    <div class="text-weight-medium">{{ tituloVisor }}</div>
                    <q-space />
                    <q-btn dense flat icon="close" v-close-popup />
                </q-bar>
                <visor-covol v-if="dialogVisor" :reporte="reporteVisor" :mostrar-ejemplo="false" :guardar-al-cargar="false" />
            </q-card>
        </q-dialog>
    </div>
</template>

<script>
import axios from 'axios'
import JSZip from 'jszip'
import VisorCovol from './VisorCovol.vue'
import { leerArchivo, revisar, resumenGeneral } from './covolMensual'

const MESES = ['ENERO', 'FEBRERO', 'MARZO', 'ABRIL', 'MAYO', 'JUNIO', 'JULIO', 'AGOSTO', 'SEPTIEMBRE', 'OCTUBRE', 'NOVIEMBRE', 'DICIEMBRE']

// satscraper: lo llama el front directo. Configúralo en quasar.conf.js → build.env
//   SATSCRAPER_URL: JSON.stringify('https://satscraper.contago.com.mx'), SATSCRAPER_KEY: JSON.stringify('…')
const SCRAPER_URL = (process.env.SATSCRAPER_URL || 'https://satscraper.contago.com.mx').replace(/\/+$/, '')
const SCRAPER_KEY = process.env.SATSCRAPER_KEY || 'sk_live_ZKW1xxMycQNCOVQ_ETwIWCo5pPU5nOhjf0YXkqgKMAg'
const scraper = axios.create({ baseURL: SCRAPER_URL, headers: { 'X-API-KEY': SCRAPER_KEY } })

const ESTADOS = {
    procesando: { texto: 'En proceso', color: 'blue-7' },
    listo: { texto: 'Lista', color: 'green-7' },
    error: { texto: 'Error', color: 'red-7' },
    fallido: { texto: 'Falló', color: 'red-7' },
    no_encontrado: { texto: 'No encontrada', color: 'grey-7' },
}

export default {
    components: { VisorCovol },
    data() {
        const anioActual = new Date().getFullYear()
        const anios = []
        for (let a = anioActual; a >= 2020; a--) anios.push(a)
        return {
            anio: anioActual,
            anios,
            meses: [],
            seleccion: [],
            cargando: false,
            solicitando: false,
            solicitandoMes: null,
            ocupado: {},              // { mes: 'consultar' | 'procesar' | 'ver' | 'zip' }
            sondeo: null,
            segundosSondeo: 20,
            dialogVisor: false,
            reporteVisor: null,
            tituloVisor: '',
            columns: [
                { name: 'mes', label: 'Mes', align: 'left', field: 'nombreMes' },
                { name: 'solicitud', label: 'Solicitud', align: 'left', field: r => r.solicitud ? r.solicitud.status : '' },
                { name: 'documentos', label: 'Documentos en el SAT', align: 'left', field: 'documentos' },
                { name: 'archivos', label: 'Archivos', align: 'left', field: 'archivos' },
                { name: 'expira', label: 'ZIP disponible', align: 'left', field: 'expira' },
                { name: 'guardado', label: 'Histórico', align: 'left', field: 'productos' },
                { name: 'acciones', label: '', align: 'right', field: 'acciones' },
            ],
        }
    },
    computed: {
        token() {
            return this.$store.state.usuario;
        },
        rutaAxios() {
            return this.$store.state.rutaMongoStore
        },
        url() {
            return this.rutaAxios + 'Gasolineros/covol/sat/' + this.token.rfc
        },
        conteo() {
            const c = { procesando: 0, listas: 0, guardados: 0, pendientes: 0 }
            this.meses.forEach(m => {
                const s = m.solicitud
                if (s && s.status === 'procesando') c.procesando++
                if (s && s.status === 'listo') c.listas++
                if (m.productos) c.guardados++
                if (s && s.status === 'listo' && !m.productos && this.TieneMensual(m)) c.pendientes++
            })
            return c
        },
    },
    created() {
        this.Cargar()
    },
    beforeDestroy() {
        this.DetenerSondeo()
    },
    methods: {
        // ---------- tabla ----------
        async Cargar() {
            this.cargando = true
            try {
                const { data } = await axios.get(this.url + '/' + this.anio)
                this.meses = data
                this.seleccion = []
                this.RevisarSondeo()
            } catch (e) {
                this.Error('No se pudieron cargar las solicitudes', e)
            } finally {
                this.cargando = false
            }
        },

        PuedeSolicitar(fila) {
            const hoy = new Date()
            if (this.anio === hoy.getFullYear() && fila.mes >= hoy.getMonth() + 1) return false   // el mes no ha terminado
            return !fila.solicitud || fila.solicitud.status !== 'procesando'
        },
        TieneMensual(fila) {
            return this.Cuenta(fila, 'M_') > 0
        },
        PuedeProcesar(fila) {
            const s = fila.solicitud
            if (!s || !this.TieneMensual(fila)) return false
            if (s.rutaZip) return true
            return s.status === 'listo' && !this.Expirado(s)
        },
        Cuenta(fila, prefijo) {
            const s = fila.solicitud
            if (!s || !s.archivos) return 0
            return s.archivos.filter(a => a.split('/').pop().toUpperCase().startsWith(prefijo)).length
        },
        Expirado(s) {
            return !!s.archivosExpiran && new Date(s.archivosExpiran) < new Date()
        },

        // ---------- solicitar ----------
        async Solicitar(meses) {
            if (!meses.length) return
            const ya = this.meses.filter(m => meses.indexOf(m.mes) >= 0 && m.productos).map(m => m.nombreMes)
            if (ya.length) {
                const ok = await this.Confirmar('Volver a solicitar',
                    `${ya.join(', ')} ya ${ya.length === 1 ? 'está guardado' : 'están guardados'} en el histórico. ¿Solicitar de nuevo al SAT?`)
                if (!ok) return
            }
            this.solicitando = true
            this.solicitandoMes = meses.length === 1 ? meses[0] : null
            let creadas = 0
            for (const mes of meses) {
                const nombreMes = MESES[mes - 1]
                try {
                    // Otra pestaña u otro usuario pudo haberlo pedido: se revisa antes de llamar al SAT
                    const ya = await axios.get(`${this.url}/${this.anio}/${mes}/en-proceso`)
                    if (ya.data.enProceso) {
                        this.$q.notify({ type: 'warning', message: `${nombreMes}: ya tiene una solicitud en proceso`, position: 'top-right' })
                        continue
                    }
                    // 1. Al satscraper: form-data rfc, anio, meses
                    const form = new FormData()
                    form.append('rfc', this.token.rfc.toUpperCase())
                    form.append('anio', String(this.anio))
                    form.append('meses', nombreMes)
                    const { data } = await scraper.post('/sat/controles', form)
                    if (!data || !data.job_id) throw new Error('El servicio no devolvió job_id')
                    // 2. A la API: se registra el job para seguirlo
                    await axios.post(this.url + '/solicitud', {
                        jobId: data.job_id,
                        anio: this.anio,
                        mes,
                        status: data.status || 'procesando',
                        usuario: this.token.nombre || this.token.usuario || null,
                    })
                    creadas++
                } catch (e) {
                    await this.Error(`${nombreMes}: no se pudo solicitar`, e)
                }
            }
            if (creadas) this.$q.notify({ type: 'positive', message: `${creadas} solicitud(es) enviadas al SAT`, position: 'top-right' })
            this.solicitando = false
            this.solicitandoMes = null
            await this.Cargar()
        },

        // ---------- estado ----------
        async Consultar(fila, silencioso) {
            if (!fila.solicitud) return
            this.$set(this.ocupado, fila.mes, 'consultar')
            try {
                // 1. Estado en el satscraper
                let respuesta
                try {
                    respuesta = (await scraper.get('/sat/controles/' + fila.solicitud.jobId)).data
                } catch (e) {
                    if (e.response && e.response.status === 404) respuesta = { status: 'no_encontrado', error: 'El servicio ya no tiene esta solicitud.' }
                    else throw e
                }
                // 2. Se guarda en la API tal cual
                const { data } = await axios.put(this.url + '/solicitud/' + fila.solicitud.jobId, respuesta)
                fila.solicitud = data
                // Lista con mensual y sin guardar → se guarda sola
                if (data.status === 'listo' && !fila.productos && this.TieneMensual(fila)) await this.Procesar(fila, false)
                else if (!silencioso && data.status !== 'procesando') {
                    this.$q.notify({ type: 'info', message: `${fila.nombreMes}: ${this.TextoStatus(data.status)}`, position: 'top-right' })
                }
            } catch (e) {
                if (!silencioso) this.Error('No se pudo consultar', e)
            } finally {
                this.$set(this.ocupado, fila.mes, null)
            }
        },

        RevisarSondeo() {
            const hay = this.meses.some(m => m.solicitud && m.solicitud.status === 'procesando')
            if (hay && !this.sondeo) {
                this.sondeo = setInterval(async () => {
                    const enProceso = this.meses.filter(m => m.solicitud && m.solicitud.status === 'procesando')
                    for (const f of enProceso) await this.Consultar(f, true)
                    if (!this.meses.some(m => m.solicitud && m.solicitud.status === 'procesando')) this.DetenerSondeo()
                }, this.segundosSondeo * 1000)
            } else if (!hay) {
                this.DetenerSondeo()
            }
        },
        DetenerSondeo() {
            if (this.sondeo) clearInterval(this.sondeo)
            this.sondeo = null
        },

        // ---------- ZIP ----------
        async BajarZip(fila) {
            const s = fila.solicitud
            try {
                // Copia en el servidor (no expira)
                if (s.rutaZip) {
                    const resp = await axios.get(this.url + '/' + s.jobId + '/zip', { responseType: 'blob' })
                    return resp.data
                }
                // Del satscraper; se sube a la API para que quede guardado (si tiene RutaArchivos configurado)
                const resp = await scraper.get('/sat/controles/' + s.jobId + '/zip', { responseType: 'blob' })
                const blob = resp.data
                try {
                    const form = new FormData()
                    form.append('archivo', blob, `COVOL_${this.token.rfc}_${s.anio}-${String(s.mes).padStart(2, '0')}_${s.jobId}.zip`)
                    const { data } = await axios.post(this.url + '/' + s.jobId + '/zip', form)
                    if (data.guardado) s.rutaZip = 'servidor'
                } catch (x) {
                    console.log('No se pudo guardar el ZIP en el servidor', x)
                }
                return blob
            } catch (e) {
                // Con responseType blob el error de la API ({ error }) llega como Blob: se lee para mostrar el motivo
                const d = e && e.response && e.response.data
                let msg = (e && e.message) || 'Error al descargar'
                if (d instanceof Blob) {
                    try { msg = JSON.parse(await d.text()).error || msg } catch (x) { /* no era JSON */ }
                }
                throw new Error(msg)
            }
        },

        /** Abre el ZIP del trabajo y lee cada mensual (M_…zip/json/xml) con la misma lógica del visor. */
        async LeerMensuales(fila) {
            const zip = await JSZip.loadAsync(await this.BajarZip(fila))
            const entradas = Object.values(zip.files).filter(f => !f.dir && f.name.split('/').pop().toUpperCase().startsWith('M_'))
            if (!entradas.length) throw new Error('El ZIP no trae el reporte mensual (M_).')
            const leidos = []
            for (const e of entradas) {
                const nombre = e.name.split('/').pop()
                const blob = await e.async('blob')
                const archivo = new File([blob], nombre)
                const { datos, meta } = await leerArchivo(archivo)
                leidos.push({ nombre, datos, meta })
            }
            return leidos
        },

        async Procesar(fila, manual) {
            if (manual && fila.productos) {
                const ok = await this.Confirmar('Reemplazar en el histórico',
                    `${fila.nombreMes} ${this.anio} ya está guardado. ¿Reemplazarlo con lo descargado del SAT?`)
                if (!ok) return
            }
            this.$set(this.ocupado, fila.mes, 'procesar')
            const guardados = []
            const errores = []
            try {
                const leidos = await this.LeerMensuales(fila)
                for (const l of leidos) {
                    try {
                        const productos = resumenGeneral(l.datos, l.meta, revisar(l.datos, l.meta))
                            .map(p => Object.assign({}, p, { fuente: 'SAT' }))
                        const { data } = await axios.post(this.rutaAxios + 'Gasolineros/resumen/' + this.token.rfc, {
                            nombreArchivo: l.nombre,
                            usuario: this.token.nombre || this.token.usuario || null,
                            productos,
                        })
                        guardados.push(data.claveInstalacion + '|' + data.periodo)
                    } catch (e) {
                        errores.push(l.nombre + ': ' + this.Mensaje(e))
                    }
                }
            } catch (e) {
                errores.push(this.Mensaje(e))
            }
            try {
                await axios.post(this.url + '/' + fila.solicitud.jobId + '/procesada', { guardados, errores })
            } catch (e) { /* solo es la marca; lo guardado ya quedó */ }

            if (guardados.length) this.$q.notify({ type: 'positive', message: `${fila.nombreMes}: guardado en el histórico (${guardados.join(', ')})`, position: 'top-right' })
            errores.forEach(er => this.$q.notify({ type: 'negative', message: `${fila.nombreMes}: ${er}`, position: 'top-right', timeout: 10000 }))
            this.$set(this.ocupado, fila.mes, null)
            await this.Cargar()
        },

        async Ver(fila) {
            this.$set(this.ocupado, fila.mes, 'ver')
            try {
                const leidos = await this.LeerMensuales(fila)
                this.reporteVisor = leidos[0].datos
                this.tituloVisor = leidos[0].nombre + (leidos.length > 1 ? `  (+${leidos.length - 1} instalación(es) más en el ZIP)` : '')
                this.dialogVisor = true
            } catch (e) {
                this.Error('No se pudo abrir el reporte', e)
            } finally {
                this.$set(this.ocupado, fila.mes, null)
            }
        },

        async DescargarZip(fila) {
            this.$set(this.ocupado, fila.mes, 'zip')
            try {
                const blob = await this.BajarZip(fila)
                const a = document.createElement('a')
                a.href = URL.createObjectURL(blob)
                a.download = `COVOL_${this.token.rfc}_${this.anio}-${String(fila.mes).padStart(2, '0')}.zip`
                document.body.appendChild(a)
                a.click()
                a.remove()
                setTimeout(() => URL.revokeObjectURL(a.href), 2000)
            } catch (e) {
                this.Error('No se pudo descargar el ZIP', e)
            } finally {
                this.$set(this.ocupado, fila.mes, null)
            }
        },

        // ---------- utilerías ----------
        TextoStatus(s) { return ESTADOS[s] ? ESTADOS[s].texto : s },
        ColorStatus(s) { return ESTADOS[s] ? ESTADOS[s].color : 'grey-7' },
        Fecha(f) {
            if (!f) return ''
            const d = new Date(f)
            return isNaN(d) ? f : d.toLocaleDateString('es-MX')
        },
        FechaHora(f) {
            if (!f) return ''
            const d = new Date(f)
            return isNaN(d) ? f : d.toLocaleString('es-MX', { dateStyle: 'short', timeStyle: 'short' })
        },
        Confirmar(titulo, mensaje) {
            return new Promise(resolve => {
                this.$q.dialog({
                    title: titulo, message: mensaje, persistent: true,
                    cancel: { label: 'Cancelar', flat: true, noCaps: true },
                    ok: { label: 'Continuar', color: 'red-8', noCaps: true },
                }).onOk(() => resolve(true)).onCancel(() => resolve(false))
            })
        },
        Mensaje(e) {
            // Los errores de axios con responseType blob traen el JSON dentro de un Blob
            const d = e && e.response && e.response.data
            if (d && d.error) return d.error
            if (d && d.detail) return typeof d.detail === 'string' ? d.detail : JSON.stringify(d.detail)
            if (e && e.response) return e.response.status + ' ' + ((e && e.message) || '')
            return (e && e.message) || String(e)
        },
        async Error(titulo, e) {
            let msg = this.Mensaje(e)
            const d = e && e.response && e.response.data
            if (d instanceof Blob) {
                try { msg = JSON.parse(await d.text()).error || msg } catch (x) { /* no era JSON */ }
            }
            this.$q.notify({ type: 'negative', message: titulo + ': ' + msg, position: 'top-right', timeout: 8000 })
        },
    },
}
</script>

<style>
.solicitudes-sat .vc-mono {
    font-family: "JetBrains Mono", ui-monospace, Consolas, monospace;
    font-size: .78rem;
}
</style>
