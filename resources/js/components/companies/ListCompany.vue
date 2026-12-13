<template>
    <div>
        <div class="company-card" v-for="(item, index) in company" :key="index">
            <!-- ENCABEZADO -->
            <div class="company-header">
                <div class="company-title">
                    <i class="fi fi-building"></i>
                    <span>Información de la empresa</span>
                </div>

                <div class="company-nit">
                    NIT: <strong>{{ item.nit }}</strong>
                </div>
            </div>

            <!-- INFORMACIÓN -->
            <div class="company-content">
                <!-- DATOS DE LA EMPRESA -->
                <div class="company-section">
                    <div class="company-section-title">
                        <i class="fi fi-briefcase"></i>
                        Datos generales
                    </div>

                    <div class="company-grid company-grid-2">
                        <div class="company-info-card">
                            <small>Empresa</small>
                            <strong>{{ item.name }}</strong>
                        </div>

                        <div class="company-info-card">
                            <small>Representante</small>
                            <strong>{{ item.representative }}</strong>
                        </div>
                    </div>
                </div>

                <!-- UBICACIÓN Y CONTACTO -->
                <div class="company-section">
                    <div class="company-section-title">
                        <i class="fi fi-map-marker"></i>
                        Contacto y ubicación
                    </div>

                    <div class="company-grid company-grid-3">
                        <div class="company-info-card">
                            <small>Teléfono</small>
                            <strong>{{ item.phone }}</strong>
                        </div>

                        <div class="company-info-card">
                            <small>Dirección</small>
                            <strong>{{ item.direction }}</strong>
                        </div>

                        <div class="company-info-card">
                            <small>Ciudad</small>
                            <strong>{{ item.city }}</strong>
                        </div>
                    </div>
                </div>
            </div>

            <!-- ACCIONES -->
            <div class="company-footer">
                <button
                    type="button"
                    @click="$emit('show', item)"
                    class="btn btn-company-view"
                >
                    <i class="fi fi-eye"></i>
                    Gestionar información
                </button>
            </div>
        </div>
    </div>
</template>

<script>
import { mapState } from "vuex";

export default {
    data() {
        return {
            totalPages: 1,
            currentPage: 1,
        };
    },

    computed: {
        ...mapState(["company", "status", "urlcompany", "urlcompanies"]),
    },

    created() {
        this.getList();
    },

    methods: {
        getList() {
            this.$store.dispatch("Companyactions");
        },
    },
};
</script>
