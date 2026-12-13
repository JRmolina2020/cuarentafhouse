<template>
    <div>
        <div class="row">
            <div class="col-lg-6 col-xs-12 col-sm-12 mt-3">
                <div class="alert alert-primary" role="alert">
                    Resultado de ventas, ganancias y total
                </div>
                <div class="input-group">
                    <input
                        class="form-control form-control-sm"
                        type="date"
                        v-model="date"
                        placeholder=".form-control-sm"
                    />
                    <input
                        class="form-control form-control-sm"
                        type="date"
                        v-model="datetwo"
                        min=""
                        placeholder=".form-control-sm"
                    />
                    <!-- select categorie -->
                    <select v-model="form.type" v-if="this.datetwo != ''">
                        <option
                            v-for="item in categories"
                            :key="item.id"
                            :value="item.id"
                        >
                            {{ item.name }}
                        </option>
                    </select>

                    <button
                        v-if="this.datetwo != ''"
                        class="btn btn-outline-secondary btn-sm"
                        @click="getDate()"
                        type="button"
                    >
                        Buscar
                    </button>
                </div>
            </div>
            <div class="col-lg-6 col-xs-12 col-sm-12 mt-3">
                <div class="alert alert-warning" role="alert">
                    Resultado de ventas por vendedor
                </div>
                <div class="input-group">
                    <input
                        class="form-control form-control-sm"
                        type="date"
                        v-model="dateuser"
                        placeholder=".form-control-sm"
                    />
                    <input
                        class="form-control form-control-sm"
                        type="date"
                        v-model="datetwouser"
                        min=""
                        placeholder=".form-control-sm"
                    />

                    <button
                        v-if="this.datetwouser != ''"
                        class="btn btn-outline-secondary btn-sm"
                        @click="getDateUser()"
                        type="button"
                    >
                        Buscar
                    </button>
                </div>
            </div>
        </div>

        <div class="row mt-3">
            <div class="col-lg-6 col-12">
                <div class="form-group">
                    <input
                        type="text"
                        class="form-control form-control-sm"
                        v-model="filters.name.value"
                        placeholder="Buscar referencia"
                    />
                </div>
                <div class="table-responsive mt-3">
                    <VTable
                        :data="gain"
                        :filters="filters"
                        :page-size="10"
                        :currentPage.sync="currentPage"
                        @totalPagesChanged="totalPages = $event"
                        class="table"
                    >
                        <template #head>
                            <tr>
                                <VTh sortKey="name">Nombre</VTh>
                                <th>Cant</th>
                                <th>Total</th>
                                <th>Costo</th>
                                <th>Ganancia</th>
                            </tr>
                        </template>
                        <template #body="{ rows }">
                            <tr v-for="row in rows" :key="row.name">
                                <td>{{ row.name }}</td>
                                <td>{{ row.quantity }}</td>
                                <td v-can="'ver indicador'">
                                    {{ row.tot | currency }}
                                </td>
                                <td v-can="'ver indicador'">
                                    {{ row.cost | currency }}
                                </td>
                                <td v-can="'ver indicador'">
                                    {{ row.gain | currency }}
                                </td>
                            </tr>
                        </template>
                    </VTable>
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
            <div class="col-lg-6 col-xs-12 col-sm-12">
                <table class="table mt-3">
                    <thead>
                        <tr>
                            <th scope="col">Vendedor</th>
                            <th scope="col">total</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="(item, index) in usertot" :key="'u' + index">
                            <td>{{ item.name }}</td>
                            <td>{{ item.tot | currency }}</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
        <div class="row">
            <div class="col-lg-3">
                <table class="table">
                    <thead>
                        <tr>
                            <th>TOTAL VENTA</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr
                            v-for="(item, index) in gaintot"
                            :key="'venta' + index"
                        >
                            <td>
                                <strong style="font-size: 22px">
                                    $ {{ item.gaintot | currency }}
                                </strong>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>

            <div class="col-lg-3">
                <table class="table">
                    <thead>
                        <tr>
                            <th>TOTAL GANANCIA</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr
                            v-for="(item, index) in gaintotf"
                            :key="'ganancia' + index"
                        >
                            <td>
                                <strong style="font-size: 22px; color: #198754">
                                    $ {{ item.gain | currency }}
                                </strong>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

        <div class="row mt-3">
            <div class="col-lg-6">
                <div
                    class="alert"
                    v-for="(item, index) in gaintotPayment"
                    :key="'b' + index"
                    role="alert"
                >
                    <p>TOT HOY ${{ item.gaintotp | currency }}</p>
                </div>
            </div>
        </div>
        <div class="col-lg-6">
            <table class="table">
                <thead>
                    <tr>
                        <th>MEDIO DE PAGO</th>
                        <th class="text-right">TOTAL</th>
                    </tr>
                </thead>

                <tbody>
                    <tr v-for="(item, index) in efectyCategory" :key="index">
                        <td>{{ item.medio_pago }}</td>
                        <td class="text-right">
                            <strong>$ {{ item.total | currency }}</strong>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</template>
<script>
import { mapState } from "vuex";
import date_now from "../mixins/date";

export default {
    data() {
        return {
            form: {
                type: 1,
                type_payment: 1,
            },
            totalPages: 1,
            currentPage: 1,
            date: "",
            datetwo: "",
            dateuser: "",
            datetwouser: "",
            filters: {
                name: { value: "", keys: ["name"] },
            },
        };
    },
    computed: {
        ...mapState([
            "gain",
            "gaintot",
            "gaintotf",
            "gaintotPayment",
            "usertot",
            "categories",
            "money",
            "efectyCategory",
        ]),
    },
    created() {
        this.getList();
        this.getListUser();
        this.getCategorie();
        this.getListMoney();
    },
    methods: {
        getListMoney() {
            this.$store.dispatch("Moneyactions");
        },
        getCategorie() {
            this.$store.dispatch("Categorieactions");
        },
        getList() {
            let obj = {
                prop1: date_now,
                prop2: date_now,
                type: this.form.type,
            };
            this.$store.dispatch("Gainactions", obj);
            this.$store.dispatch("Gaintotactions", obj);
            this.$store.dispatch("Gaintotfactions", obj);
        },
        getListUser() {
            let obj = {
                prop1: date_now,
                prop2: date_now,
            };
            this.$store.dispatch("Usertotactions", obj);
        },

        getDate() {
            let obj = {
                prop1: this.date,
                prop2: this.datetwo,
                type: this.form.type,
            };

            this.$store.dispatch("Gainactions", obj);
            this.$store.dispatch("Gaintotactions", obj);
            this.$store.dispatch("Gaintotfactions", obj);

            // CONSULTAR EFECTIVO POR CATEGORIA
            this.$store.dispatch("EfectyCategoryactions", {
                prop1: this.date,
                prop2: this.datetwo,
                category: this.form.type,
            });
        },
        getDatePayment() {
            let obj = {
                prop1: this.date,
                prop2: this.datetwo,
                type: this.form.type_payment,
                type2: this.form.type,
            };
            this.$store.dispatch("GaintotPaymentactions", obj);
            //efectivo
            this.$store.dispatch("EfectyCategoryactions", {
                prop1: this.date,
                prop2: this.datetwo,
                category: this.form.type,
            });
        },

        getDateUser() {
            let obj = {
                prop1: this.dateuser,
                prop2: this.datetwouser,
            };
            this.$store.dispatch("Useractions", obj);
            this.$store.dispatch("Usertotactions", obj);
        },
    },
};
</script>
