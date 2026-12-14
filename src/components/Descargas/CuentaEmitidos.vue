<template>
  <div class="ce-root">
    <!-- DIALOG LOADING -->
    <q-dialog v-model="dialog" persistent transition-show="scale" transition-hide="scale">
      <q-card style="width: 100px; height: 110px" flat>
        <q-card-section>
          <div class="text-center">
            <q-spinner-cube color="blue" size="5.5em" />
          </div>
        </q-card-section>
      </q-card>
    </q-dialog>

    <!-- DIALOG VERIFICAR SAT -->
    <q-dialog v-model="dialogConciliaSat" transition-show="scale" transition-hide="scale">
      <q-card style="min-width: 460px">
        <q-card-section class="bg-primary text-white q-py-sm">
          <div class="text-subtitle1" style="font-weight: 600">
            {{ cabeceraConciliacionSat }}
          </div>
        </q-card-section>
        <q-card-section class="q-pa-sm">
          <q-table dense flat :data="itemsConciliaSat" :columns="columnsConciliaSat" row-key="tipo"
            :rows-per-page-options="[0]" :pagination.sync="pagination">
            <template v-slot:body="props">
              <q-tr :props="props">
                <q-td key="tipo" :props="props">{{ props.row.tipo }}</q-td>
                <q-td key="cuentaC" :props="props" class="text-right">{{
                  FormatoMiles(props.row.cuentaC)
                }}</q-td>
                <q-td key="cuentaS" :props="props" class="text-right">{{
                  FormatoMiles(props.row.cuentaS)
                }}</q-td>
                <q-td key="diferencia" :props="props" class="text-right">
                  <span :class="props.row.diferencia === 0 ? 'text-green-7' : 'text-red-7'
                    " style="font-weight: 600">
                    {{ FormatoMiles(props.row.diferencia) }}
                  </span>
                </q-td>
              </q-tr>
            </template>
          </q-table>
        </q-card-section>
        <q-card-actions vertical class="items-stretch q-gutter-y-sm">
          <div class="text-caption text-grey-6 text-center">Última consulta: {{ fechaConciliaSat }}</div>
          <consulta-comprobantes
            :rfc="token.rfc"
            :tipo-descarga="'emitidos'"
            :fecha-inicio="fechaInicio"
            :fecha-fin="fechaFin"
            @completado="onConsultaCompletada"
            @error="onConsultaError"
            class="full-width"
          />

          <descarga-comprobantes
            :rfc="token.rfc"
            :tipo-descarga="'emitidos'"
            :fecha-inicio="fechaInicio"
            :fecha-fin="fechaFin"
            @completado="onDescargaCompletada"
            @error="onDescargaError"
            class="full-width"
          />
        </q-card-actions>
      </q-card>
    </q-dialog>

    <!-- DIALOG DESCARGA XML / PDF (solo vigentes) -->
    <q-dialog v-model="dialogZip" :persistent="zip.ocupado" transition-show="scale" transition-hide="scale">
      <q-card style="min-width: 520px; max-width: 600px">
        <q-card-section class="bg-primary text-white q-py-sm row items-center">
          <div class="text-subtitle1" style="font-weight: 600">Descargar XML y PDF — {{ zip.mes }} {{ selectedAnio }}</div>
          <q-space />
          <q-btn v-if="!zip.ocupado" flat round dense icon="close" v-close-popup />
        </q-card-section>

        <q-card-section v-if="zip.cargando" class="text-center q-pa-lg">
          <q-spinner-dots color="primary" size="32px" />
          <div class="text-caption text-grey-7">Contando los comprobantes vigentes del mes...</div>
        </q-card-section>

        <template v-else>
          <!-- TIPOS -->
          <q-card-section class="q-pb-sm">
            <div class="text-caption text-grey-8 q-mb-xs">Comprobantes vigentes</div>
            <div v-for="g in zip.grupos" :key="g.tipo" class="row items-center no-wrap">
              <q-checkbox v-model="zip.tipos" :val="g.tipo" dense :disable="zip.ocupado || zip.parte > 0" :label="NombreTipo(g.tipo)" />
              <q-space />
              <span class="text-caption">{{ FormatoMiles(g.cantidad) }}
                <span v-if="g.publicoGeneral" class="text-grey-6">({{ FormatoMiles(g.publicoGeneral) }} público en general)</span>
              </span>
            </div>
            <div v-if="!zip.grupos.length" class="text-caption text-grey-6">No hay comprobantes vigentes en el mes.</div>
          </q-card-section>
          <q-separator />

          <!-- CONTENIDO Y DESCARGA -->
          <q-card-section class="q-gutter-y-sm">
            <div class="text-caption text-grey-8">Contenido del ZIP</div>
            <q-option-group v-model="zip.contenido" inline dense :disable="zip.ocupado || zip.parte > 0"
              :options="[{ label: 'XML', value: 'xml' }, { label: 'PDF', value: 'pdf' }, { label: 'XML y PDF', value: 'ambos' }]" />

            <div v-if="zip.contenido === 'xml'" class="text-caption text-grey-7">
              {{ FormatoMiles(totalTipos) }} XML en un solo ZIP, armado en el servidor.
              Si alguno no está en disco va listado en FALTANTES.txt.
            </div>
            <template v-else>
              <div class="row items-center q-gutter-md">
                <q-toggle v-model="zip.sinPublico" label="Sin público en general" dense :disable="zip.ocupado || zip.parte > 0" />
                <q-select v-model="zip.tamParte" :options="[500, 1000, 2000]" label="Por ZIP" dense outlined
                  style="width: 110px" :disable="zip.ocupado || zip.parte > 0" />
              </div>
              <div class="text-caption text-grey-7">
                {{ FormatoMiles(totalPdf) }} comprobantes<span v-if="partesPdf > 1"> en {{ partesPdf }} ZIP de hasta {{ FormatoMiles(zip.tamParte) }}</span>.
                Cada ZIP trae {{ zip.contenido === 'ambos' ? 'las carpetas XML/ y PDF/ de los mismos comprobantes' : 'la carpeta PDF/' }}.
                Los PDF se generan en el navegador.
              </div>
            </template>

            <div v-if="zip.etapa || zip.parte > 0">
              <q-linear-progress :value="ValorProgreso" :indeterminate="zip.etapa === 'xml' && !zip.xmlProgreso"
                color="green-7" rounded size="6px" />
              <div class="text-caption text-grey-8 q-mt-xs">
                <template v-if="zip.etapa === 'xml'">Armando el ZIP de XML en el servidor...</template>
                <template v-else-if="zip.etapa === 'xmlParte'">ZIP {{ zip.parte + 1 }} de {{ partesPdf }}: trayendo los XML...</template>
                <template v-else-if="zip.etapa === 'pdf'">ZIP {{ zip.parte + 1 }} de {{ partesPdf }}: PDF {{ FormatoMiles(zip.pdfHechos) }}/{{ FormatoMiles(zip.pdfTotal) }}</template>
                <template v-else-if="zip.etapa === 'comprimir'">ZIP {{ zip.parte + 1 }} de {{ partesPdf }}: comprimiendo...</template>
                <template v-else>{{ zip.parte }} de {{ partesPdf }} ZIP descargado(s)</template>
                <span v-if="zip.errores" class="text-red-8"> · {{ zip.errores }} con error (ERRORES.txt)</span>
              </div>
            </div>
          </q-card-section>

          <q-card-actions align="right">
            <q-btn v-if="zip.etapa === 'pdf'" flat no-caps color="red-8" label="Detener" @click="zip.cancelar = true" />
            <q-btn v-if="zip.parte > 0 && !zip.ocupado" flat no-caps color="grey-8" label="Empezar de nuevo" @click="ReiniciarPdf" />
            <template v-if="zip.contenido === 'xml'">
              <q-btn unelevated no-caps color="green-8" icon="mdi-download" label="Descargar ZIP"
                :loading="zip.ocupado" :disable="!totalTipos" @click="DescargarXml" />
            </template>
            <template v-else>
              <q-btn v-if="partesPdf > 1" unelevated no-caps color="green-8" icon="mdi-download"
                :label="zip.terminado ? 'Listo' : 'ZIP ' + (zip.parte + 1)"
                :loading="zip.ocupado && !zip.todas" :disable="zip.ocupado || !totalPdf || zip.terminado" @click="DescargarParte" />
              <q-btn unelevated no-caps color="green-10" icon="mdi-download-multiple"
                :label="partesPdf > 1 ? 'Todos los ZIP' : (zip.terminado ? 'Listo' : 'Descargar ZIP')"
                :loading="zip.todas" :disable="zip.ocupado || !totalPdf || zip.terminado" @click="DescargarTodas" />
            </template>
          </q-card-actions>
        </template>
      </q-card>
    </q-dialog>

    <!-- ── FILTROS ── -->
    <div class="ce-filters">
      <div style="display: flex; align-items: flex-end; gap: 8px; flex-wrap: wrap">
        <div class="row">
          <div class="ce-title">Comprobantes Emitidos</div>
        </div>
      </div>
      <div class="row q-gutter-sm">
        <q-select dense outlined v-model="selectedAnio" :options="itemsAnios" style="width: 180px" hide-bottom-space />
        <q-btn dense unelevated color="green-1" text-color="green-9" icon="mdi-magnify" style="width: 180px"
          label="Consultar" @click="GetReporte" />

        <!-- <div v-if="totalAnual" class="ce-total-badge">
          Total {{ selectedAnio }}: {{ FormatoMiles(totalAnual) }}
        </div> -->
      </div>
    </div>

    <!-- ── PASOS ── -->
    <div class="ce-steps">
      <!-- PASO 1: SINCRONIZACIÓN -->
      <div class="ce-step">
        <div class="ce-step__header">
          <span class="ce-step__num ce-step__num--1">1</span>
          <div>
            <div class="ce-step__title">Sincronización</div>
            <div class="ce-step__desc">
              Clasifica los XML descargados en sus carpetas por tipo, año y mes.
            </div>
          </div>
        </div>
        <div class="ce-step__content">
          <div class="ce-step__status">
            <span :class="[
              'ce-dot',
              pendientes > 0 ? 'ce-dot--warn' : 'ce-dot--ok',
            ]"></span>
            <span :class="pendientes > 0 ? 'text-orange-9' : 'text-green-8'" style="font-size: 11px; font-weight: 500">
              {{ pendientes > 0 ? `${pendientes} XML pendientes por clasificar` : 'Sin archivos pendientes' }}
            </span>
          </div>
          <q-btn unelevated color="green-1" text-color="green-9" icon="mdi-folder-move-outline" label="Sincronizar"
            :loading="separando" :disable="pendientes === 0" @click="separarXmls" />
        </div>
      </div>

      <div class="ce-arrow">
        <q-icon name="mdi-chevron-right" size="20px" color="grey-4" />
      </div>

      <!-- PASO 2: CONCILIACIÓN -->
      <div class="ce-step">
        <div class="ce-step__header">
          <span class="ce-step__num ce-step__num--2">2</span>
          <div>
            <div class="ce-step__title">Conciliación</div>
            <div class="ce-step__desc">
              Lee los XML de las carpetas y guarda los comprobantes en el
              sistema.
            </div>
          </div>
        </div>
        <div class="ce-step__content">
          <div class="ce-step__status">
            <span :class="['ce-dot', conciliando ? 'ce-dot--warn' : 'ce-dot--ok']"></span>
            <span :class="conciliando ? 'text-orange-9' : 'text-green-8'" style="font-size: 11px; font-weight: 500">
              {{ conciliando ? textoConciliacion : 'Listo para conciliar' }}
            </span>
          </div>
          <q-linear-progress v-if="conciliando" :value="progresoConciliacion" color="green-7" rounded size="6px" />
          <div class="row q-col-gutter-sm" style="align-items: center">
            <div class="col-4">
              <q-select dense outlined v-model="selectedMes" :options="itemsMes" label="Mes"
                hide-bottom-space class="full-width" :disable="conciliando" />
            </div>
            <div class="col-4">
              <q-btn unelevated color="green-1" text-color="green-9" icon="mdi-database-import" label="Conciliar mes"
                :loading="conciliando" :disable="conciliando" @click="Conciliar" class="full-width" />
            </div>
            <div class="col-4">
              <q-btn unelevated color="green-1" text-color="green-9" icon="mdi-database-sync" label="Todo el año"
                :loading="conciliando" :disable="conciliando" @click="ConciliarPeriodo" class="full-width" />
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ── TABS TABLA / GRÁFICA ── -->
    <div class="ce-card">
      <q-tabs v-model="vistaTab" dense align="left" active-color="primary" indicator-color="primary" narrow-indicator
        class="q-px-sm">
        <q-tab name="tabla" icon="mdi-table" label="Resumen" />
        <q-tab name="grafica" icon="mdi-chart-bar" label="Gráfica" />
      </q-tabs>
      <q-separator />

      <q-tab-panels v-model="vistaTab" animated>
        <!-- TABLA -->
        <q-tab-panel name="tabla" class="q-pa-none">
          <q-table dense flat :data="itemsDescargas" :columns="columns" row-key="mes" :rows-per-page-options="[0]"
            :pagination.sync="pagination">
            <template v-slot:body="props">
              <q-tr :props="props">
                <q-td key="acciones" :props="props" auto-width>
                  <q-btn flat dense round color="green-9" icon="mdi-table" @click="ConciliaSat(props.row)">
                    <q-tooltip>Verificar contra el SAT</q-tooltip>
                  </q-btn>
                  <q-btn flat dense round color="blue-9" icon="mdi-folder-zip-outline" :disable="!props.row.total"
                    @click="AbrirZip(props.row)">
                    <q-tooltip>Descargar XML y PDF del mes</q-tooltip>
                  </q-btn>
                </q-td>
                <q-td key="mes" :props="props">{{ props.row.mes }}</q-td>
                <q-td key="ingreso" :props="props" class="text-right">{{
                  FormatoMiles(props.row.ingreso)
                }}</q-td>
                <q-td key="notasCredito" :props="props" class="text-right">{{
                  FormatoMiles(props.row.notasCredito)
                }}</q-td>
                <q-td key="complementoPago" :props="props" class="text-right">{{
                  FormatoMiles(props.row.complementoPago)
                }}</q-td>
                <q-td key="nomina" :props="props" class="text-right">{{
                  FormatoMiles(props.row.nomina)
                }}</q-td>
                <q-td key="total" :props="props" class="text-right" style="font-weight: 600">{{
                  FormatoMiles(props.row.total) }}</q-td>
              </q-tr>
              <q-tr v-if="props.rowIndex === itemsDescargas.length - 1"
                style="background:#eaf3de;border-top:2px solid #e2e6f0;">
                <q-td style="font-weight:700"></q-td>
                <q-td style="font-weight:700">TOTAL</q-td>
                <q-td class="text-right" style="font-weight:600">{{ FormatoMiles(totales.ingreso) }}</q-td>
                <q-td class="text-right" style="font-weight:600">{{ FormatoMiles(totales.notasCredito) }}</q-td>
                <q-td class="text-right" style="font-weight:600">{{ FormatoMiles(totales.complementoPago) }}</q-td>
                <q-td class="text-right" style="font-weight:600">{{ FormatoMiles(totales.nomina) }}</q-td>
                <q-td class="text-right" style="font-weight:700">{{ FormatoMiles(totales.total) }}</q-td>
                <q-td />
              </q-tr>
            </template>
          </q-table>
        </q-tab-panel>

        <!-- GRÁFICA -->
        <q-tab-panel name="grafica" class="q-pa-md">
          <chart-component :chartData="chartData" :chartTitle="charTitleE" />
        </q-tab-panel>
      </q-tab-panels>
    </div>
  </div>
</template>

<script>
import axios from "axios";
import ChartComponent from "../Graficas/ChartComponent.vue";
import { QSpinnerCube } from "quasar";
import ConsultaComprobantes from "../DescargasScraper/Consultacomprobantes.vue";
import DescargaComprobantes from "../DescargasScraper/Descargacomprobantes .vue";
import JSZip from "jszip";
// ⚠ Las mismas funciones de PDF que usas en el componente de comprobantes recibidos (ajusta las rutas):
import pdfComprobante from "../../pdf/pdfComprobante.js";
import { Pago20Base64 } from "../../components/Pdf/ComprobantePagoBase64.js";
import { CartaPorte30Base64 } from "../../components/Pdf/CartaPorte30Base64.js";
import { ComercioExterior20 } from "../../components/Pdf/ComercioExterior20.js";
import { generarCodigoQR } from "../../components/Pdf/qrcodeGenerator.js";

const ORIGEN = "Emitidos";   // en el componente de recibidos: "Recibidos"
// Misma API de la que lees el comprobante completo para el PDF
const RUTA_COMPROBANTE = "https://api-beta-erp.contago.com.mx/api/Comprobantes/GetComprobanteAsync/";
const COLECCIONES = ORIGEN === "Emitidos"
  ? { I: "comprobantes_emitidos", E: "comprobantes_emitidos", P: "comprobantes_pagos", N: "comprobantes_nomina" }
  : { I: "comprobantes_recibidos", E: "comprobantes_recibidos", P: "comprobantes_pagos_recibidos", N: "comprobantes_nomina_recibidos" };

export default {
  name: "CuentaEmitidos",
  components: { ChartComponent, ConsultaComprobantes, DescargaComprobantes },

  data() {
    return {
      vistaTab: "tabla",

      itemsAnios: [
        "2026",
        "2025",
        "2024",
        "2023",
        "2022",
        "2021",
        "2020",
        "2019",
        "2018", '2017', '2016'
      ],
      itemsMes: [
        { label: "Enero", value: 1 },
        { label: "Febrero", value: 2 },
        { label: "Marzo", value: 3 },
        { label: "Abril", value: 4 },
        { label: "Mayo", value: 5 },
        { label: "Junio", value: 6 },
        { label: "Julio", value: 7 },
        { label: "Agosto", value: 8 },
        { label: "Septiembre", value: 9 },
        { label: "Octubre", value: 10 },
        { label: "Noviembre", value: 11 },
        { label: "Diciembre", value: 12 },
      ],
      selectedAnio: 2026,
      selectedMes: null,

      dialog: false,
      separando: false,
      pendientes: 0,

      dataResult: null,
      chartData: null,
      charTitleE: "",

      columns: [
        {
          name: "acciones",
          align: "center",
          label: "SAT",
          field: "acciones",
          sortable: false,
        },
        {
          name: "mes",
          align: "left",
          label: "Mes",
          field: "mes",
          sortable: true,
        },
        {
          name: "ingreso",
          align: "right",
          label: "Ingresos",
          field: "ingreso",
          sortable: true,
        },
        {
          name: "notasCredito",
          align: "right",
          label: "Notas de crédito",
          field: "notasCredito",
          sortable: true,
        },
        {
          name: "complementoPago",
          align: "right",
          label: "Comp. de pago",
          field: "complementoPago",
          sortable: true,
        },
        {
          name: "nomina",
          align: "right",
          label: "Nómina",
          field: "nomina",
          sortable: true,
        },
        {
          name: "total",
          align: "right",
          label: "Total",
          field: "total",
          sortable: true,
        },
      ],
      itemsDescargas: [],
      pagination: { rowsPerPage: 0 },

      dialogConciliaSat: false,
      columnsConciliaSat: [
        {
          name: "tipo",
          align: "left",
          label: "Tipo",
          field: "tipo",
          sortable: true,
        },
        {
          name: "cuentaC",
          align: "right",
          label: "ContaGo",
          field: "cuentaC",
          sortable: true,
        },
        {
          name: "cuentaS",
          align: "right",
          label: "SAT",
          field: "cuentaS",
          sortable: true,
        },
        {
          name: "diferencia",
          align: "right",
          label: "Diferencia",
          field: "diferencia",
          sortable: true,
        },
      ],
      itemsConciliaSat: [],
      fechaConciliaSat: null,
      cabeceraConciliacionSat: "",
      mesConciliacion: 0,
      
      //PARA LA CONCILIACION
      fechaInicio: null,
      fechaFin: null,

      conciliando: false,
      jobConciliacion: null,
      timerConciliacion: null,

      // DESCARGA XML / PDF
      dialogZip: false,
      zip: {
        mes: "", numMes: 0, grupos: [], tipos: [], cargando: false, ocupado: false, etapa: "",
        xmlProgreso: 0,
        contenido: "ambos",               // xml | pdf | ambos
        sinPublico: false, tamParte: 1000,
        parte: 0, terminado: false, todas: false, cancelar: false,
        cola: [], cursor: null,           // por dónde va la paginación: tipos pendientes y "siguiente" del tipo actual
        pdfHechos: 0, pdfTotal: 0, errores: 0,
      },
      ObjLogo: null,   // ⚠ cárgalo igual que en tu componente de recibidos (logo de la empresa para el PDF)
    };
  },

  computed: {
    token() {
      return this.$store.state.usuario;
    },
    rutaAxios() {
      return this.$store.state.rutaMongoStore;
    },
    rutaDescargas() {
      return this.$store.state.rutaDescargas;
    },
    // FoliosMesController: resumen, páginas de folios y ZIP de XML
    rutaFolios() {
      return this.$store.state.rutaMongoStore + "FoliosMes/";
    },

    empresa() {
      return this.$store.state.empresaStore || {};
    },
    totalTipos() {
      return this.zip.grupos.filter((g) => this.zip.tipos.indexOf(g.tipo) >= 0).reduce((a, g) => a + g.cantidad, 0);
    },
    totalPdf() {
      return this.zip.grupos.filter((g) => this.zip.tipos.indexOf(g.tipo) >= 0)
        .reduce((a, g) => a + g.cantidad - (this.zip.sinPublico ? g.publicoGeneral : 0), 0);
    },
    ValorProgreso() {
      if (this.zip.etapa === "xml") return this.zip.xmlProgreso;
      if (this.zip.etapa === "pdf") return this.zip.pdfTotal ? this.zip.pdfHechos / this.zip.pdfTotal : 0;
      return this.partesPdf ? this.zip.parte / this.partesPdf : 0;
    },
    partesPdf() {
      return Math.ceil(this.totalPdf / this.zip.tamParte) || 0;
    },
    totalAnual() {
      return this.itemsDescargas.reduce((s, r) => s + (r.total || 0), 0);
    },
    totales() {
      return {
        ingreso: this.itemsDescargas.reduce((s, r) => s + r.ingreso, 0),
        notasCredito: this.itemsDescargas.reduce((s, r) => s + r.notasCredito, 0),
        complementoPago: this.itemsDescargas.reduce((s, r) => s + r.complementoPago, 0),
        nomina: this.itemsDescargas.reduce((s, r) => s + r.nomina, 0),
        total: this.itemsDescargas.reduce((s, r) => s + r.total, 0),
      }
    },
        progresoConciliacion() {
      const j = this.jobConciliacion;
      return j && j.total ? j.procesados / j.total : 0;
    },
    textoConciliacion() {
      const j = this.jobConciliacion;
      if (!j) return "Conciliando...";
      const mes = j.mesActual ? ` ${j.mesActual}` : "";
      return `Conciliando${mes} (${j.procesados}/${j.total})`;
    },
  },
 created() {
  this.GetReporte();
  this.GetPendientes();
  this.RevisarConciliacionActiva();
},
beforeDestroy() {
  this.DetenerPolling();
},

  methods: {
    // ── Paso 1: Sincronización ───────────────────────────────
    async GetPendientes() {
      try {
        const { data } = await axios.get(
          this.rutaDescargas + `Descargas/pendientes/${this.token.rfc}`
        );
        this.pendientes = data.pendientes;
      } catch (_) { }
    },

    async separarXmls() {
      this.separando = true;
      try {
        let respuesta = await axios.post(
          this.rutaDescargas + `Descargas/PostEncarpetaXML/${this.token.rfc}`
        );
        this.$q.notify({
          type: "positive",
          message: "Archivos clasificados correctamente.",
        });
        await this.GetPendientes();
      } catch (err) {
        this.$q.notify({
          type: "negative",
          message:
            err?.response?.data?.error || "Error al clasificar los archivos.",
        });
      } finally {
        this.separando = false;
      }
    },

    // ── Paso 2: Conciliación ─────────────────────────────────

   Conciliar() {
  if (!this.selectedMes) {
    this.$q.notify({ type: "warning", message: "Selecciona un mes primero." });
    return;
  }
  this.IniciarConciliacion([this.selectedMes.label.toLowerCase()]);
},

ConciliarPeriodo() {
  this.IniciarConciliacion(this.itemsMes.map((m) => m.label.toLowerCase()));
},

async IniciarConciliacion(meses) {
  if (this.conciliando) return;
  this.conciliando = true;
  try {
    const { data } = await axios.post(this.rutaDescargas + "Descargas/IniciarConciliacion", {
      rfc: this.token.rfc,
      año: String(this.selectedAnio),
      tipo: "Emitido",
      meses,
    });
    this.jobConciliacion = data;
    this.ProgramarPolling();
  } catch (err) {
    if (err?.response?.status === 409) {
      // Ya había una corriendo: nos enganchamos a esa
      this.jobConciliacion = err.response.data;
      this.$q.notify({ type: "info", message: "Ya hay una conciliación en curso." });
      this.ProgramarPolling();
      return;
    }
    this.conciliando = false;
    this.$q.notify({
      type: "negative",
      message: err?.response?.data?.error || "No se pudo iniciar la conciliación.",
    });
  }
},

ProgramarPolling(ms = 3000) {
  this.DetenerPolling();
  this.timerConciliacion = setTimeout(this.ConsultarEstadoConciliacion, ms);
},

DetenerPolling() {
  if (this.timerConciliacion) {
    clearTimeout(this.timerConciliacion);
    this.timerConciliacion = null;
  }
},

async ConsultarEstadoConciliacion() {
  if (!this.jobConciliacion) return;
  try {
    const { data } = await axios.get(
      this.rutaDescargas + `Descargas/EstadoConciliacion/${this.jobConciliacion.id}`
    );
    this.jobConciliacion = data;

    if (data.estado === "EnProceso") {
      this.ProgramarPolling();
      return;
    }

    this.conciliando = false;
    if (data.estado === "Completado") {
      this.$q.notify({ type: "positive", message: "Conciliación terminada." });
      this.GetReporte();
    } else {
      this.$q.notify({ type: "negative", message: data.mensaje || "Error en la conciliación." });
    }
  } catch (err) {
    if (err?.response?.status === 404) {
      // El servidor se reinició y el job se perdió
      this.conciliando = false;
      this.$q.notify({ type: "warning", message: "Se perdió el seguimiento de la conciliación. Vuelve a ejecutarla." });
      return;
    }
    this.ProgramarPolling(5000); // error de red: reintenta
  }
},

async RevisarConciliacionActiva() {
  try {
    const { data } = await axios.get(
      this.rutaDescargas + `Descargas/ConciliacionActiva/${this.token.rfc}/Emitido`
    );
    if (data && data.id) {
      this.jobConciliacion = data;
      this.conciliando = true;
      this.ProgramarPolling();
    }
  } catch (_) {}
},

    // ── Reporte ──────────────────────────────────────────────
    async GetReporte() {
      this.dialog = true;
      this.itemsDescargas = [];
      try {
        const { data } = await axios.get(
          `${this.rutaAxios}Comprobante/GetCuentaComprobantesAsync/erp_${this.token.rfc}/${this.selectedAnio}`
        );
        for (const a of data) {
          a.total = a.ingreso + a.notasCredito + a.complementoPago + a.nomina;
        }
        this.dataResult = data;
        this.itemsDescargas = [...data];
        this.GetGrafica();
      } catch (err) {
        console.error(err);
      } finally {
        this.dialog = false;
      }
    },

    async GetGrafica() {
      const ingresos = this.dataResult.map((item) => item.ingreso);
      const nominas = this.dataResult.map((item) => item.nomina);
      const pagos = this.dataResult.map((item) => item.complementoPago);
      const notas = this.dataResult.map((item) => item.notasCredito);

      const sumaIngresos = this.dataResult.reduce(
        (acumulador, actual) => acumulador + actual.ingreso,
        0
      );
      const sumaNotas = this.dataResult.reduce(
        (acumulador, actual) => acumulador + actual.notasCredito,
        0
      );
      const sumaNominas = this.dataResult.reduce(
        (acumulador, actual) => acumulador + actual.nomina,
        0
      );
      const sumaPagos = this.dataResult.reduce(
        (acumulador, actual) => acumulador + actual.complementoPago,
        0
      );
      const sumaTotal = sumaIngresos + sumaNotas + sumaNominas + sumaPagos;

      let ObjIngresos = {
        label: "Ingresos: " + this.FormatoMiles(sumaIngresos),
        backgroundColor: "rgba(0, 163, 92, 0.5)",
        borderColor: "rgba(0, 163, 92)",
        borderWidth: 1,
        data: ingresos,
      };

      let ObjNomina = {
        label: "Nómina: " + this.FormatoMiles(sumaNominas),
        backgroundColor: "rgba(255, 148, 166, 0.5)",
        borderColor: "rgba(255, 148, 166)",
        borderWidth: 1,
        data: nominas,
      };

      let ObjPagos = {
        label: "Complementos de Pago: " + this.FormatoMiles(sumaPagos),
        backgroundColor: "rgba(255, 108, 55, 0.5)",
        borderColor: "rgba(255, 108, 55)",
        borderWidth: 1,
        data: pagos,
      };

      let ObjNotas = {
        label: "Notas de Crédito: " + this.FormatoMiles(sumaNotas),
        backgroundColor: "rgba(54, 162, 235, 0.5)",
        borderColor: "rgba(54, 162, 235)",
        borderWidth: 1,
        data: notas,
      };

      let chartDatas = {
        labels: [
          "ENERO",
          "FEBRERO",
          "MARZO",
          "ABRIL",
          "MAYO",
          "JUNIO",
          "JULIO",
          "AGOSTO",
          "SEPTIEMBRE",
          "OCTUBRE",
          "NOVIEMBRE",
          "DICIEMBRE",
        ],
        datasets: [],
      };
      chartDatas.datasets.push(ObjIngresos);
      chartDatas.datasets.push(ObjNomina);
      chartDatas.datasets.push(ObjPagos);
      chartDatas.datasets.push(ObjNotas);
      this.chartData = { ...chartDatas };
      this.charTitleE = "Emitidos: " + this.FormatoMiles(sumaTotal);
    },
    // ── Verificar SAT ────────────────────────────────────────
    async ConciliaSat(item) {
      this.$q.loading.show({
        spinner: QSpinnerCube,
        spinnerColor: "purple",
        spinnerSize: 140,
        message: "Consultando con la plataforma del SAT...",
        messageColor: "white",
      });
      const mesesIdx = [
        "ENERO",
        "FEBRERO",
        "MARZO",
        "ABRIL",
        "MAYO",
        "JUNIO",
        "JULIO",
        "AGOSTO",
        "SEPTIEMBRE",
        "OCTUBRE",
        "NOVIEMBRE",
        "DICIEMBRE",
      ];
      const año = this.selectedAnio;
      const mes = mesesIdx.indexOf(item.mes) + 1;
      const dia = new Date(this.selectedAnio, mes, 0).getDate(); // usa "mes" (el nuevo), no this.mesConciliacion (el viejo)
      this.mesConciliacion = mes;

      const mesTexto = String(mes).padStart(2, '0');
      const diaTexto = String(dia).padStart(2, '0');

      this.fechaInicio = `${this.selectedAnio}-${mesTexto}-01`;
      this.fechaFin = `${this.selectedAnio}-${mesTexto}-${diaTexto}`;
      
      this.itemsConciliaSat = [];
      this.cabeceraConciliacionSat = `Verificación SAT — ${item.mes} ${año}`;

      const conciliacion = await this.GetConciliaSat(año, mes);
      const campos = ["ingreso", "notasCredito", "complementoPago", "nomina"];
      const lista = ["INGRESO", "EGRESO", "PAGO", "NÓMINA"];
      if (conciliacion) {
        lista.forEach((tipo, i) => {
          this.itemsConciliaSat.push({
            tipo,
            cuentaC: item[campos[i]],
            cuentaS: conciliacion[i].cantidad,
            diferencia: item[campos[i]] - conciliacion[i].cantidad,
          });
        });
        this.dialogConciliaSat = true;
      } 
      else {
        lista.forEach((tipo, i) => {
          this.itemsConciliaSat.push({
            tipo,
            cuentaC: item[campos[i]],
            cuentaS: 0,
            diferencia: item[campos[i]] - 0,
          });
        });
        this.dialogConciliaSat = true;
        this.$q.notify({
          type: "negative",
          position: "top-right",
          message:
            "Sin datos del SAT. ",
        });
      }

      console.log(this.itemsConciliaSat);
      this.$q.loading.hide();
    },

    async ConsultaSat() {
      this.$q.loading.show({
        spinner: QSpinnerCube,
        spinnerColor: "purple",
        spinnerSize: 140,
        message: "Consultando con la plataforma del SAT...",
        messageColor: "white",
      });
      const dia = new Date(this.selectedAnio, this.mesConciliacion, 0).getDate();
      const fI = `${this.selectedAnio}-${this.mesConciliacion}-01`;
      const fF = `${this.selectedAnio}-${this.mesConciliacion}-${dia}`;
      this.$q.loading.hide();
    },

    async GetConciliaSat(año, mes) {
      try {
        const { data } = await axios.get(
          `${this.rutaDescargas}Descargas/GetConcilacionSatAsync/${this.token.rfc}/${año}/${mes}/Emitidos`
        );
        this.fechaConciliaSat = data.fechaConsulta;
        return data.detalle;
      } catch (_) {
        return null;
      }
    },

    async GetConciliacionSat(mes, año, fI, fF) {
      try {
        const { data } = await axios.get(
          `https://api-scrapper-a.contago.com.mx/Metadata/${fI}/${fF}/Emitidos/${this.token.rfc}`
        );
        const ingreso = data.ingreso || 0;
        const egreso = data.egreso || 0;
        const pago = data.pago || 0;
        const nomina = data["nómina"] || 0;
        if (ingreso + egreso + pago + nomina === 0) return null;
        const items = [
          { tipo: "Ingreso", cantidad: ingreso },
          { tipo: "Egreso", cantidad: egreso },
          { tipo: "Pago", cantidad: pago },
          { tipo: "Nomina", cantidad: nomina },
        ];
        await this.PostConciliaSat(mes, año, items);
        return items;
      } catch (err) {
        console.error(err);
        return null;
      }
    },

    async PostConciliaSat(mes, año, items) {
      try {
        await axios.post(
          `${this.rutaDescargas}Descargas/PostConcilacionSatAsync/${this.token.rfc}`,
          {
            año,
            mes,
            tipo: "Emitidos",
            fechaConsulta: new Date(),
            detalle: items,
          }
        );
      } catch (err) {
        console.error(err);
      }
    },

    // ── Descarga XML / PDF (solo vigentes) ───────────────────
    NombreTipo(t) {
      return { I: "Ingresos", E: "Notas de crédito", P: "Pagos", N: "Nómina" }[t] || t;
    },
    NombreMesNum() {
      return String(this.zip.numMes).padStart(2, "0");
    },
    Guardar(blob, nombre) {
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = nombre;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(a.href), 3000);
    },
    async MensajeError(err, porDefecto) {
      const d = err && err.response && err.response.data;
      if (d instanceof Blob) {
        try { return JSON.parse(await d.text()).error || porDefecto; } catch (_) { return porDefecto; }
      }
      return (d && d.error) || porDefecto;
    },

    async AbrirZip(item) {
      const meses = ["ENERO", "FEBRERO", "MARZO", "ABRIL", "MAYO", "JUNIO", "JULIO", "AGOSTO", "SEPTIEMBRE", "OCTUBRE", "NOVIEMBRE", "DICIEMBRE"];
      this.zip.mes = item.mes;
      this.zip.numMes = meses.indexOf(String(item.mes).toUpperCase()) + 1;
      this.zip.grupos = [];
      this.zip.tipos = [];
      this.ReiniciarPdf();
      this.zip.cargando = true;
      this.dialogZip = true;
      try {
        const { data } = await axios.get(
          `${this.rutaFolios}GetFoliosMesResumenAsync/erp_${this.token.rfc}/${this.selectedAnio}/${this.zip.numMes}`,
          { params: { origen: ORIGEN } }
        );
        this.zip.grupos = data.grupos || [];
        this.zip.tipos = this.zip.grupos.map((g) => g.tipo);
      } catch (err) {
        this.$q.notify({ type: "negative", message: await this.MensajeError(err, "No se pudo consultar el mes.") });
        this.dialogZip = false;
      } finally {
        this.zip.cargando = false;
      }
    },

    // XML: un solo ZIP que arma el servidor (mismo API que GetXmlAsync)
    async DescargarXml() {
      this.zip.ocupado = true;
      this.zip.etapa = "xml";
      this.zip.xmlProgreso = 0;
      try {
        const resp = await axios.get(`${this.rutaFolios}ZipXmlMesAsync/${this.token.rfc}/${this.selectedAnio}/${this.zip.numMes}`, {
          params: { origen: ORIGEN, tipos: this.zip.tipos.join(",") },
          responseType: "blob",
          timeout: 0,
          onDownloadProgress: (e) => {
            // El servidor no sabe el tamaño final (lo arma al vuelo): se avanza por MB recibidos
            this.zip.xmlProgreso = e.total ? e.loaded / e.total : 0;
          },
        });
        this.Guardar(resp.data, `XML_${ORIGEN.toUpperCase()}_${this.token.rfc}_${this.selectedAnio}-${this.NombreMesNum()}.zip`);

        this.$q.notify({ type: "positive", message: "ZIP de XML descargado." });
      } catch (err) {
        this.$q.notify({ type: "negative", message: await this.MensajeError(err, "No se pudo descargar el ZIP de XML.") });
      } finally {
        this.zip.ocupado = false;
        this.zip.etapa = "";
      }
    },

    ReiniciarPdf() {
      this.zip.parte = 0;
      this.zip.terminado = false;
      this.zip.cola = [];
      this.zip.cursor = null;
      this.zip.pdfHechos = 0;
      this.zip.pdfTotal = 0;
      this.zip.errores = 0;
      this.zip.cancelar = false;
    },

    // Siguientes "n" folios, recorriendo los tipos en orden y paginando con el cursor del servidor
    async SiguientesFolios(n) {
      if (this.zip.parte === 0 && !this.zip.cola.length) {
        this.zip.cola = ["I", "E", "P", "N"].filter((t) => this.zip.tipos.indexOf(t) >= 0);
        this.zip.cursor = null;
      }
      const folios = [];
      while (folios.length < n && this.zip.cola.length) {
        const tipo = this.zip.cola[0];
        const { data } = await axios.get(
          `${this.rutaFolios}GetFoliosMesPaginaAsync/erp_${this.token.rfc}/${this.selectedAnio}/${this.zip.numMes}/${tipo}`,
          { params: { origen: ORIGEN, despuesDe: this.zip.cursor || "", limite: n - folios.length, sinPublicoGeneral: this.zip.sinPublico } }
        );
        (data.items || []).forEach((it) => folios.push(Object.assign({ tipo }, it)));
        if (data.siguiente) {
          this.zip.cursor = data.siguiente;
        } else {
          this.zip.cola.shift();          // se acabó este tipo: sigue el siguiente desde el inicio
          this.zip.cursor = null;
        }
      }
      return folios;
    },

    NombreArchivoZip(c) {
      const sf = [c.serie, c.folio].filter(Boolean).join("");
      return [c.rfcReceptor, sf, c.folioFiscal].filter(Boolean).join("_").replace(/[\\/:*?"<>|]/g, "-");
    },

    async PdfBase64(c) {
      const { data: x } = await axios.get(`${RUTA_COMPROBANTE}erp_${this.token.rfc}/${COLECCIONES[c.tipo]}/${c.folioFiscal}`);
      const color = `#${this.empresa.color || "1976D2"}`;
      const extraQr = x.timbreFiscalDigital.selloCFD.slice(-8);
      x.timbreFiscalDigital.cadenaOriginal = "||1.1|" + x.folioFiscal + "|" + x.timbreFiscalDigital.fechaTimbrado + "|" +
        x.timbreFiscalDigital.rfcProvCertif + "|" + x.timbreFiscalDigital.selloCFD + "|" + x.timbreFiscalDigital.noCertificadoSAT + "||";
      const codigoQR = await generarCodigoQR(x.folioFiscal, x.emisor.rfc, x.receptor.rfc, x.total, extraQr);

      let base64 = "";
      switch (String(x.tipoComprobanteInterno || c.tipoComprobanteInterno || "").toUpperCase()) {
        case "PAGO":
          base64 = await Pago20Base64(x, x.tipoComprobanteInterno, x.estatus, color, codigoQR, this.ObjLogo);
          break;
        case "CARTA PORTE":
          base64 = await CartaPorte30Base64(x, x.tipoComprobanteInterno, x.estatus, color, codigoQR, this.ObjLogo);
          break;
        case "COMERCIO EXTERIOR":
          base64 = await ComercioExterior20(x, x.tipoComprobanteInterno, x.estatus, color, codigoQR, this.ObjLogo);
          break;
        default:   // FACTURA, NOTA CREDITO (y nómina mientras no haya plantilla propia)
          base64 = await pdfComprobante.comprobanteBase64(x, x.tipoComprobanteInterno, x.estatus, color, codigoQR, this.ObjLogo);
      }
      return String(base64 || "").split(",").pop();   // "data:application/pdf;base64,…" o solo el base64
    },

    // XML de una lista de folios: ZIP del servidor (FoliosMes/ZipXmlFoliosAsync) que se copia a la carpeta XML/
    async AgregarXmlDeFolios(zipParte, folios) {
      const resp = await axios.post(
        `${this.rutaFolios}ZipXmlFoliosAsync/${this.token.rfc}/${this.selectedAnio}/${this.zip.numMes}`,
        folios.map((c) => c.folioFiscal),
        { params: { origen: ORIGEN }, responseType: "blob", timeout: 0 }
      );
      const zipXml = await JSZip.loadAsync(resp.data);
      const carpeta = zipParte.folder("XML");
      const archivos = Object.values(zipXml.files).filter((f) => !f.dir);
      for (const f of archivos) carpeta.file(f.name.split("/").pop(), await f.async("uint8array"));
    },

    // Un ZIP: los siguientes tamParte comprobantes, con XML y/o PDF según "contenido"
    async DescargarParte() {
      this.zip.ocupado = true;
      this.zip.cancelar = false;
      let completa = false;
      // Por si se detiene: se regresa la paginación a como estaba antes de este ZIP
      const antes = { cola: this.zip.cola.slice(), cursor: this.zip.cursor };
      try {
        this.zip.etapa = "pdf";
        this.zip.pdfHechos = 0;
        this.zip.pdfTotal = 0;
        const folios = await this.SiguientesFolios(this.zip.tamParte);
        if (!folios.length) {
          this.zip.terminado = true;
          return false;
        }
        const numParte = this.zip.parte + 1;
        const zip = new JSZip();
        const errores = [];

        if (this.zip.contenido !== "pdf") {
          this.zip.etapa = "xmlParte";
          await this.AgregarXmlDeFolios(zip, folios);
        }

        if (this.zip.contenido !== "xml") {
          this.zip.etapa = "pdf";
          const carpetaPdf = zip.folder("PDF");
          this.zip.pdfHechos = 0;
          this.zip.pdfTotal = folios.length;
          let i = 0;
          const trabajador = async () => {
            while (i < folios.length && !this.zip.cancelar) {
              const c = folios[i++];
              try {
                carpetaPdf.file(this.NombreArchivoZip(c) + ".pdf", await this.PdfBase64(c), { base64: true });
              } catch (e) {
                errores.push(`PDF ${c.folioFiscal}: ${(e && e.message) || e}`);
              }
              this.zip.pdfHechos++;
            }
          };
          await Promise.all([trabajador(), trabajador(), trabajador()]);
        }

        if (this.zip.cancelar) {
          this.$q.notify({ type: "warning", message: `ZIP ${numParte} detenido; no se descargó. Puedes volver a generarlo.` });
          this.zip.cola = antes.cola;
          this.zip.cursor = antes.cursor;
          return false;
        }
        if (errores.length) zip.file("ERRORES.txt", errores.join("\r\n"));
        this.zip.errores += errores.length;

        this.zip.etapa = "comprimir";
        const blob = await zip.generateAsync({ type: "blob", compression: "DEFLATE", compressionOptions: { level: 6 } });
        const contenido = { xml: "XML", pdf: "PDF", ambos: "XML_PDF" }[this.zip.contenido];
        const sufijo = this.partesPdf > 1 ? `_parte-${String(numParte).padStart(2, "0")}` : "";
        this.Guardar(blob, `${contenido}_${ORIGEN.toUpperCase()}_${this.token.rfc}_${this.selectedAnio}-${this.NombreMesNum()}${sufijo}.zip`);
        this.zip.parte = numParte;
        this.zip.terminado = !this.zip.cola.length;
        completa = true;
      } catch (err) {
        this.zip.cola = antes.cola;
        this.zip.cursor = antes.cursor;
        this.$q.notify({ type: "negative", message: await this.MensajeError(err, "No se pudo generar el ZIP.") });
      } finally {
        this.zip.ocupado = false;
        this.zip.etapa = "";
      }
      return completa;
    },

    async DescargarTodas() {
      this.zip.todas = true;
      try {
        while (!this.zip.terminado && !this.zip.cancelar) {
          const ok = await this.DescargarParte();
          if (!ok) break;
        }
        if (this.zip.terminado) {
          this.$q.notify({ type: "positive", message: this.zip.parte > 1 ? `Listo: ${this.zip.parte} ZIP descargados.` : "ZIP descargado." });
        }
      } finally {
        this.zip.todas = false;
      }
    },

    FormatoMiles(value) {
      return (value || 0).toLocaleString("en-US");
    },

    async onConsultaCompletada (respuesta) {
      const datos = respuesta.por_tipo
      const año = this.selectedAnio;
      const mes = this.mesConciliacion;

      //VAMOS A GUARDAR EN MONGO
      const ingreso = datos["Ingreso"]["vigentes"] || 0;
      const egreso = datos["Egreso"]["vigentes"] || 0;
      const pago = datos["Pago"]["vigentes"] || 0;
      const nomina = datos["Nomina"]["vigentes"] || 0;
      const traslado = datos["Traslado"]["vigentes"] || 0;
      const items = [
        { tipo: "Ingreso", cantidad: ingreso },
        { tipo: "Egreso", cantidad: egreso },
        { tipo: "Pago", cantidad: pago },
        { tipo: "Nomina", cantidad: nomina },
        { tipo: "Nomina", cantidad: nomina },
        { tipo: "Traslado", cantidad: traslado },
        { tipo: "Cancelados", cantidad: respuesta.uuids_cancelados.length },
      ];
      await this.PostConciliaSat(mes, año, items);
      const mapaTipos = {
        Ingreso: 'INGRESO',
        Egreso: 'EGRESO',
        Pago: 'PAGO',
        Nomina: 'NÓMINA',
      }

      this.itemsConciliaSat = this.itemsConciliaSat.map((item) => {
        const llaveApi = Object.keys(mapaTipos).find((key) => mapaTipos[key] === item.tipo)
        const cuentaS = llaveApi && datos[llaveApi] ? datos[llaveApi].vigentes : 0

        return {
          ...item,
          cuentaS,
          diferencia: item.cuentaC - cuentaS,
        }
      })

      this.$q.notify({
        type: 'positive',
        message: `Proceso completado`,
      })
      
    },

    onConsultaError (mensaje) {
      this.$q.notify({ type: 'negative', message: mensaje })
    },

    async onDescargaCompletada (respuesta) {
      console.log(respuesta)
      const totalXml = respuesta.result?.total_xml
      const carpeta = respuesta.result?.carpeta
      await this.GetPendientes()

      this.$q.notify({
        type: 'positive',
        message: `Se descargaron ${totalXml} XML en ${carpeta}`,
      })
    },

    onDescargaError (mensaje) {
      this.$q.notify({ type: 'negative', message: mensaje })
    },
  },
};
</script>

<style scoped>
.ce-root {
  display: flex;
  flex-direction: column;
  gap: 10px;
  padding: 12px;
  background: #f4f6fb;
  min-height: 100vh;
}

.ce-steps {
  display: flex;
  align-items: stretch;
  gap: 0;
  background: #fff;
  border: 0.5px solid #e2e6f0;
  border-radius: 10px;
  overflow: hidden;
}

.ce-step {
  flex: 1;
  padding: 14px 16px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.ce-step:first-child {
  border-right: 0.5px solid #e2e6f0;
}

.ce-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0 2px;
}

.ce-step__header {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.ce-step__num {
  width: 22px;
  height: 22px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 11px;
  font-weight: 600;
  flex-shrink: 0;
  margin-top: 1px;
}

.ce-step__num--1 {
  background: #e6f1fb;
  color: #0c447c;
}

.ce-step__num--2 {
  background: #eaf3de;
  color: #27500a;
}

.ce-step__title {
  font-size: 13px;
  font-weight: 600;
  color: #0f1623;
  line-height: 1.2;
}

.ce-step__desc {
  font-size: 11px;
  color: #7b86a0;
  line-height: 1.4;
  margin-top: 2px;
}

.ce-step__content {
  padding-left: 32px;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.ce-step__status {
  display: flex;
  align-items: center;
  gap: 5px;
}

.ce-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  flex-shrink: 0;
}

.ce-dot--ok {
  background: #639922;
}

.ce-dot--warn {
  background: #ef9f27;
}

.ce-filters {
  background: #fff;
  border: 0.5px solid #e2e6f0;
  border-radius: 10px;
  padding: 10px 14px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 8px;
}

.ce-flbl {
  font-size: 10px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #7b86a0;
  margin-bottom: 3px;
}

.ce-total-badge {
  background: #eaf3de;
  color: #27500a;
  font-size: 20px;
  font-weight: 600;
  padding: 4px 10px;
  border-radius: 6px;
}

.ce-title {
  color: #27500a;
  font-size: 20px;
  font-weight: 600;
  padding: 4px 10px;
}

.ce-card {
  background: #fff;
  border: 0.5px solid #e2e6f0;
  border-radius: 10px;
  overflow: hidden;
}
</style>