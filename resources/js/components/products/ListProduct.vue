<template>
    <div>
        <!-- BUSCADOR -->
        <div class="form-group">
            <input
                type="text"
                class="form-control"
                v-model="filters.name.value"
                placeholder="Buscar productos"
            />
        </div>

        <!-- TABLA DE PRODUCTOS -->
        <div class="table-responsive mt-3">
            <VTable
                :data="productspro"
                :filters="filters"
                :page-size="10"
                :currentPage.sync="currentPage"
                @totalPagesChanged="totalPages = $event"
                class="table"
            >
                <template #head>
                    <tr>
                        <VTh sortKey="name">Nombre</VTh>
                        <th>Precio M</th>
                        <th>Precio D</th>
                        <th>Tipo</th>
                        <th></th>
                        <th>Op</th>
                        <th></th>
                    </tr>
                </template>

                <template #body="{ rows }">
                    <tr
                        v-for="row in rows"
                        :key="row.id"
                        class="small py-1 border-0"
                    >
                        <!-- NOMBRE -->
                        <td class="bg-danger" v-if="row.cost == 0">
                            {{ row.name }}
                        </td>

                        <td v-else>
                            {{ row.name }}
                        </td>

                        <!-- PRECIO MAYORISTA -->
                        <td>${{ row.price | currency }}</td>

                        <!-- PRECIO DETAL -->
                        <td>${{ row.price_two | currency }}</td>

                        <!-- TIPO -->
                        <td>
                            {{ row.type }}
                        </td>

                        <!-- ESTADO -->
                        <td v-can="'gestion producto'">
                            <button
                                type="button"
                                @click="thestatus(row, urlproducts, prefijo)"
                                v-bind:class="{
                                    'btn  btn-xs': true,
                                    'btn btn-primary': row.status,
                                    'btn btn-danger': row.status == 0,
                                }"
                            >
                                <i
                                    :class="
                                        row.status
                                            ? 'fi fi-toggle-on'
                                            : 'fi fi-toggle-off'
                                    "
                                    aria-hidden="true"
                                ></i>
                            </button>
                        </td>

                        <!-- EDITAR / VER PRODUCTO -->
                        <td v-can="'gestion producto'">
                            <button
                                type="button"
                                @click="$emit('show', row)"
                                class="btn bg-warning btn-xs"
                            >
                                <i class="fi fi-check"></i>
                            </button>
                        </td>

                        <!-- INFORMACIÓN DEL PRODUCTO -->
                        <td v-can="'gestion producto'">
                            <modal-info :cod="row.id">
                                <section slot="body">
                                    <div class="product-detail">
                                        <!-- PRECIOS ORIGINALES -->
                                        <div class="detail-section">
                                            <div class="detail-section-title">
                                                <i class="fi fi-wallet"></i>
                                                <span>Precios originales</span>
                                            </div>

                                            <div
                                                class="detail-grid detail-grid-3"
                                            >
                                                <div class="detail-card">
                                                    <small>Mayorista</small>
                                                    <strong>
                                                        ${{
                                                            row.priceSv
                                                                | currency
                                                        }}
                                                    </strong>
                                                </div>

                                                <div class="detail-card">
                                                    <small>Detal</small>
                                                    <strong>
                                                        ${{
                                                            row.price_twoSv
                                                                | currency
                                                        }}
                                                    </strong>
                                                </div>

                                                <div class="detail-card">
                                                    <small>Tipo de IVA</small>
                                                    <strong>
                                                        {{ row.type_iva }}%
                                                    </strong>
                                                </div>
                                            </div>
                                        </div>

                                        <!-- PRECIOS FINALES CON IVA -->
                                        <div
                                            class="detail-section"
                                            v-if="Number(row.type_iva) > 0"
                                        >
                                            <div class="detail-section-title">
                                                <i class="fi fi-receipt"></i>
                                                <span
                                                    >Precios finales con
                                                    IVA</span
                                                >
                                            </div>

                                            <div
                                                class="detail-grid detail-grid-2"
                                            >
                                                <div
                                                    class="detail-card detail-card-highlight"
                                                >
                                                    <small
                                                        >Mayorista con
                                                        IVA</small
                                                    >
                                                    <strong>
                                                        ${{
                                                            row.price | currency
                                                        }}
                                                    </strong>
                                                </div>

                                                <div
                                                    class="detail-card detail-card-highlight"
                                                >
                                                    <small>Detal con IVA</small>
                                                    <strong>
                                                        ${{
                                                            row.price_two
                                                                | currency
                                                        }}
                                                    </strong>
                                                </div>
                                            </div>
                                        </div>

                                        <!-- RENTABILIDAD -->
                                        <div class="detail-section">
                                            <div class="detail-section-title">
                                                <i
                                                    class="fi fi-chart-line-up"
                                                ></i>
                                                <span
                                                    >Rentabilidad del
                                                    producto</span
                                                >
                                            </div>

                                            <div
                                                class="detail-grid detail-grid-3"
                                            >
                                                <!-- COSTO -->
                                                <div class="detail-card">
                                                    <small>Costo</small>
                                                    <strong>
                                                        ${{
                                                            row.cost | currency
                                                        }}
                                                    </strong>
                                                </div>

                                                <!-- GANANCIA MAYORISTA -->
                                                <div
                                                    class="detail-card detail-card-profit"
                                                >
                                                    <small
                                                        >Ganancia
                                                        mayorista</small
                                                    >
                                                    <strong>
                                                        ${{
                                                            (Number(row.price) -
                                                                Number(
                                                                    row.cost
                                                                ))
                                                                | currency
                                                        }}
                                                    </strong>
                                                </div>

                                                <!-- GANANCIA DETAL -->
                                                <div
                                                    class="detail-card detail-card-profit"
                                                >
                                                    <small
                                                        >Ganancia detal</small
                                                    >
                                                    <strong>
                                                        ${{
                                                            (Number(
                                                                row.price_two
                                                            ) -
                                                                Number(
                                                                    row.cost
                                                                ))
                                                                | currency
                                                        }}
                                                    </strong>
                                                </div>
                                            </div>
                                        </div>
                                    </div>
                                </section>
                            </modal-info>
                        </td>
                    </tr>
                </template>
            </VTable>

            <!-- PAGINACIÓN -->
            <div class="text-xs-center">
                <VTPagination
                    :currentPage.sync="currentPage"
                    :total-pages="totalPages"
                    :boundary-links="true"
                    :maxPageLinks="4"
                />
            </div>
        </div>
    </div>
</template>

<script>
import { mapState } from "vuex";
import state_modified from "../../mixins/statem";
import ModalInfo from "../utilities/ModalInfo.vue";

export default {
    data() {
        return {
            state_v: 1,
            prefijo: "el producto",

            barcodeValue: "",
            barcodeint: 0,
            barcodeint2: 0,

            totalPages: 1,
            currentPage: 1,

            filters: {
                name: {
                    value: "",
                    keys: ["name"],
                },
            },
        };
    },

    mixins: [state_modified],

    computed: {
        ...mapState(["productspro", "status", "urlproducts"]),
    },

    components: {
        ModalInfo,
    },

    created() {
        this.getList();
    },

    methods: {
        barcodeTot() {
            this.barcodeint = this.barcodeint2;
        },

        getList() {
            this.$store.dispatch("Productproactions");
        },
    },
};
</script>
