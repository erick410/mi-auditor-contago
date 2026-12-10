<template>
    <q-layout view="hHh lpR fFf">
    <q-dialog v-model="dialogAsistente" position="bottom">
            <Index style="max-width: 600px; min-width: 600px;"></Index>
        </q-dialog>
        
        <q-header v-if="logueado" style="background:#E74747">
            <q-toolbar style="min-height:60px">

                <q-btn flat dense round @click="irInicio" style="background:rgba(255,255,255,.12)">
                    <q-icon name="mdi-home" color="white" size="23px" />
                </q-btn>

                <q-toolbar-title>
                    <span style="font-size:16px;font-weight:500;letter-spacing:.01em">
                        DESCARGAS
                    </span>
                </q-toolbar-title>

                <div class="rfc-chip "  style="font-size:16px;">{{ $store.state.usuario.rfc }}</div>

                <q-btn flat round dense class="header-btn" @click="irSolicitudCancelacion()">
                    <q-icon name="mdi-bell" color="white" size="23px" />
                    <q-badge color="red-8" floating style="font-size:9px">
                        {{ cuentaSolicitudes }}
                    </q-badge>
                    <q-tooltip content-style="font-size:13px">
                        Solicitudes de cancelación
                    </q-tooltip>
                </q-btn>

                <q-btn flat round dense class="header-btn" @click="drawerEmpresas = !drawerEmpresas">
                    <q-icon name="mdi-domain" color="white" size="23px" />
                    <q-tooltip content-style="font-size:13px">Empresas</q-tooltip>
                </q-btn>

                <q-btn flat round dense class="header-btn" @click="drawerPerfil = !drawerPerfil">
                    <q-icon name="mdi-account" color="white" size="23px" />
                    <q-tooltip content-style="font-size:13px">Perfil</q-tooltip>
                </q-btn>

            </q-toolbar>
        </q-header>

        <!-- DRAWER DERECHO -->
        <q-drawer :width="350" v-model="drawerPerfil" behavior="mobile" side="right" bordered>
            <drawerPerfil></drawerPerfil>
        </q-drawer>

        <!-- DRAWER EMPRESAS -->
        <q-drawer :width="350" v-model="drawerEmpresas" behavior="mobile" side="right" bordered >
            <drawerEmpresas></drawerEmpresas>
        </q-drawer>

        <!-- DRAWER IZQUIERDO -->
        <q-drawer v-model="leftDrawerOpen" show-if-above :mini="miniState" @mouseover="miniState = false"
            @mouseout="miniState = true" :width="330" :breakpoint="500" bordered content-class="bg-grey-3">
            <q-scroll-area class="fit" :horizontal-thumb-style="{ opacity: 0 }">
                <q-list padding>
                    <q-item active clickable v-ripple @click="irDescargas">
                        <q-item-section avatar>
                            <q-icon name="mdi-download" />
                        </q-item-section>
                        <q-item-section>
                            Descargas
                        </q-item-section>
                    </q-item>
                    <q-separator />
                    <q-item active clickable v-ripple @click="irDescargasXMLS">
                        <q-item-section avatar>
                            <q-icon name="mdi-file-xml-box" />
                        </q-item-section>
                        <q-item-section>
                            Descarga XML'S Scraper
                        </q-item-section>
                    </q-item>
                     <q-separator />
                    <q-item active clickable v-ripple @click="irDescargasWebService">
                        <q-item-section avatar>
                            <q-icon name="mdi-file-xml-box" />
                        </q-item-section>
                        <q-item-section>
                            Descarga CFDI/Metadata
                        </q-item-section>
                    </q-item>
                    <q-separator />
                    <q-item active clickable v-ripple @click="irRetenciones">
                        <q-item-section avatar>
                            <q-icon name="mdi-file-xml-box" />
                        </q-item-section>
                        <q-item-section>
                            Descarga Retenciones
                        </q-item-section>
                    </q-item>
                    <q-separator />
                    <!-- <q-item active clickable v-ripple @click="irDescargasMetadata">
                        <q-item-section avatar>
                            <q-icon name="mdi-package-down" />
                        </q-item-section>
                        <q-item-section>
                            Descarga Metadata Web Service
                        </q-item-section>
                    </q-item>
                    <q-separator /> -->
                    <q-item active clickable v-ripple @click="irDescargasPagos">
                        <q-item-section avatar>
                            <q-icon name="mdi-package-down" />
                        </q-item-section>
                        <q-item-section>
                            Descarga Declaraciones
                        </q-item-section>
                    </q-item>
                    <q-separator />
                    <q-item active clickable v-ripple @click="irDescargasOpinion">
                        <q-item-section avatar>
                            <q-icon name="mdi-package-down" />
                        </q-item-section>
                        <q-item-section>
                            Descarga Opinión
                        </q-item-section>
                    </q-item>
                    <q-separator />
                    <q-item active clickable v-ripple @click="irDescargasConstancia">
                        <q-item-section avatar>
                            <q-icon name="mdi-package-down" />
                        </q-item-section>
                        <q-item-section>
                            Descarga Constancia
                        </q-item-section>
                    </q-item>
                    <q-separator />
                    <q-item active clickable v-ripple @click="irDescargasAnual">
                        <q-item-section avatar>
                            <q-icon name="mdi-package-down" />
                        </q-item-section>
                        <q-item-section>
                            Descarga Declaración Anual
                        </q-item-section>
                    </q-item>
                    <q-separator />
                    <template v-if="esGasolinero">
                        <q-item active clickable v-ripple @click="irHidrocarburos">
                            <q-item-section avatar>
                                <q-icon name="mdi-package-down" />
                            </q-item-section>
                            <q-item-section>
                                Descarga Reporte Mensual Hidrocarburos
                            </q-item-section>
                        </q-item>
                        <q-separator />
                    </template>
                </q-list>
            </q-scroll-area>
        </q-drawer>

        <q-page-container>
            <router-view />
        </q-page-container>

        <q-footer style="height: 30px;" bordered class="bg-dark text-white">
            <q-toolbar>
                <q-toolbar-title>
                </q-toolbar-title>
            </q-toolbar>
        </q-footer>
    </q-layout>
</template>

<script>
import { ref } from 'vue'
import axios from "axios";
import drawerPerfil from "../DrawerPerfil/DrawerPerfil.vue"
import drawerEmpresas from "../DrawerEmpresas/DrawerEmpresas.vue"
import Index from '../Asistente/Index.vue'
import { QSpinnerCube } from 'quasar'

export default {

    name: 'MainLayout',
    components: {
        drawerPerfil,
        drawerEmpresas,
                Index

    },
    data() {
        return {
            drawerEmpresas:false,
            drawerPerfil: false,
            isDarkMode: false,
            leftDrawerOpen: false,
            drawer: false,
            miniState: true,
                        dialogAsistente: false,
                        cuentaSolicitudes: 0,

        }
    },
    computed: {
        logueado() { return this.$store.state.usuario },
        token() { return this.$store.state.usuario },
        rutaAxios() { return this.$store.state.rutaMongoStore },
        esGasolinero() { return this.$store.state.usuario.tipo === 'Gasolinera' },
            fechaHoy() {
            return new Date().toLocaleDateString('es-MX', {
                weekday: 'long', year: 'numeric', month: 'long', day: 'numeric'
            })
        },
    },
    created() {
        this.getSolicitudes()
    },
    watch: {
        isDarkMode(val) {
            // Cambia entre modo oscuro y claro
            this.$q.dark.set(val);
        }
    },
    methods: {
        irDescargas() {
            this.$router.push({ name: 'DescargasScraper' })
        },
        irDescargasXMLS() {
            this.$router.push({ name: 'DescargasScraperXMLS' })
        },

       irDescargasXMLSws() {
            this.$router.push({ name: 'DescargasXMLS' })
            this.$store.state.listaHistorialDescargasCFDIStore = []

        },
        irDescargasMetadata() {
            this.$router.push({ name: 'DescargasMetadata' })
            this.$store.state.listaHistorialDescargasMetadataStore = []
        },
        irDescargasPagos(){
            this.$router.push({ name: 'DescargasPagos' })
        },
        irInicio() {
            this.$router.push({ name: 'Home' })
        },
        irSolicitudCancelacion() {
            this.$router.push({ name: 'SolicitudCancelacion' })
        },
        irDescargasWebService(){
            this.$router.push({ name: 'DescargasWebService' })
        },
        irRetenciones(){
            this.$router.push({ name: 'Retenciones' })
        },
        irDescargasOpinion(){
            this.$router.push({ name: 'DescargasOpinion' })
        },
        irDescargasConstancia(){
            this.$router.push({ name: 'DescargasConstancia' })
        },
        irDescargasAnual(){
            this.$router.push({ name: 'DescargasAnuales' })
        },
        irHidrocarburos(){
            this.$router.push({ name: 'DescargasHidrocarburos' })
        },
        async getSolicitudes() {
            try {
                this.$q.loading.show({
                    spinner: QSpinnerCube,
                    spinnerColor: 'red-8',
                    spinnerSize: 140,
                    message: 'Consultando...'
                })
                const { data } = await axios.get(
                    `${this.rutaAxios}Comprobante/GetSolicitudesCancelacionAsync/${this.token.rfc}`
                )
                this.cuentaSolicitudes = data.length
            } catch (e) {
                console.error(e)
            } finally {
                this.$q.loading.hide()
            }
        }
    }
}
</script>
