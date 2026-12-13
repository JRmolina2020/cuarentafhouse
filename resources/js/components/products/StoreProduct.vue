<template>
    <div>
        <Modal-Resource
            v-on:clear="clear"
            sone="modal-lg"
            title="Registro de productos"
        >
            <section slot="titlebutton">Registrar productos</section>

            <section v-if="!form.id" slot="title">
                Registro de productos
            </section>

            <section v-else slot="title">Editar producto</section>

            <section slot="closebtn">
                <button
                    type="button"
                    class="close"
                    data-dismiss="modal"
                    aria-label="Close"
                >
                    <span aria-hidden="true">&times;</span>
                </button>
            </section>

            <section slot="body">
                <form
                    method="POST"
                    @submit.prevent="add(form.id, urlproducts)"
                    autocomplete="off"
                    @keypress.enter.prevent
                >
                    <!-- FILA 1 -->
                    <div class="row">
                        <div class="col-lg-3 col-md-6 col-12">
                            <div class="form-group">
                                <label for="code">Código</label>
                                <input
                                    type="text"
                                    v-validate="'required|max:20|min:1'"
                                    id="code"
                                    name="code"
                                    ref="code"
                                    class="form-control form-control-sm"
                                    :class="{
                                        'is-invalid':
                                            submitted && errors.has('code'),
                                    }"
                                    v-model="form.code"
                                    @blur="checkCode"
                                    placeholder="Código del producto"
                                />

                                <div
                                    v-if="submitted && errors.has('code')"
                                    class="invalid-feedback"
                                >
                                    {{ errors.first("code") }}
                                </div>
                            </div>
                        </div>

                        <div class="col-lg-3 col-md-6 col-12">
                            <div class="form-group">
                                <label>Categoría</label>
                                <v-select
                                    :options="categories"
                                    v-model="form.categorie_id"
                                    :reduce="(categories) => categories.id"
                                    label="name"
                                >
                                    <template #search="{ attributes, events }">
                                        <input
                                            class="vs__search"
                                            :required="!form.categorie_id"
                                            v-bind="attributes"
                                            v-on="events"
                                        />
                                    </template>
                                </v-select>
                            </div>
                        </div>

                        <div class="col-lg-3 col-md-6 col-12">
                            <div class="form-group">
                                <label for="name">Nombre</label>
                                <input
                                    type="text"
                                    id="name"
                                    ref="name"
                                    v-validate="'required|max:30|min:3'"
                                    class="form-control form-control-sm"
                                    :class="{
                                        'is-invalid':
                                            submitted && errors.has('nombre'),
                                    }"
                                    placeholder="Nombre del producto"
                                    v-model="form.name"
                                    name="nombre"
                                />

                                <div
                                    v-if="submitted && errors.has('nombre')"
                                    class="invalid-feedback"
                                >
                                    {{ errors.first("nombre") }}
                                </div>
                            </div>
                        </div>

                        <div class="col-lg-3 col-md-6 col-12">
                            <div class="form-group">
                                <label>Costo</label>
                                <currency-input
                                    v-validate="{ required: true }"
                                    class="form-control form-control-sm"
                                    v-currency="{
                                        currency: 'USD',
                                        precision: 0,
                                        locale: 'en',
                                    }"
                                    :class="{
                                        'is-invalid':
                                            submitted && errors.has('costo'),
                                    }"
                                    v-model.number="form.cost"
                                    name="costo"
                                />

                                <div
                                    v-if="submitted && errors.has('costo')"
                                    class="invalid-feedback"
                                >
                                    {{ errors.first("costo") }}
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- FILA 2 -->
                    <div class="row">
                        <div class="col-lg-4 col-md-4 col-12">
                            <div class="form-group">
                                <label>Precio mayorista</label>
                                <currency-input
                                    @change="typePrice"
                                    v-validate="
                                        'required|min_value:' +
                                        (Number(form.cost) + 1)
                                    "
                                    class="form-control form-control-sm"
                                    v-currency="{
                                        currency: 'USD',
                                        precision: 0,
                                        locale: 'en',
                                    }"
                                    :class="{
                                        'is-invalid':
                                            submitted &&
                                            errors.has('precio mayorista'),
                                    }"
                                    v-model.number="form.priceSv"
                                    name="precio mayorista"
                                />

                                <div
                                    v-if="
                                        submitted &&
                                        errors.has('precio mayorista')
                                    "
                                    class="invalid-feedback"
                                >
                                    {{ errors.first("precio mayorista") }}
                                </div>
                            </div>
                        </div>

                        <div class="col-lg-4 col-md-4 col-12">
                            <div class="form-group">
                                <label>Precio de venta</label>
                                <currency-input
                                    @change="typePrice"
                                    v-validate="
                                        'required|min_value:' +
                                        (Number(form.priceSv) + 1)
                                    "
                                    class="form-control form-control-sm"
                                    v-currency="{
                                        currency: 'USD',
                                        precision: 0,
                                        locale: 'en',
                                    }"
                                    :class="{
                                        'is-invalid':
                                            submitted &&
                                            errors.has('precio de venta'),
                                    }"
                                    v-model.number="form.price_twoSv"
                                    name="precio de venta"
                                />

                                <div
                                    v-if="
                                        submitted &&
                                        errors.has('precio de venta')
                                    "
                                    class="invalid-feedback"
                                >
                                    {{ errors.first("precio de venta") }}
                                </div>
                            </div>
                        </div>

                        <div class="col-lg-4 col-md-4 col-12">
                            <div class="form-group iva-group">
                                <label for="type_iva">Impuesto IVA</label>
                                <select
                                    id="type_iva"
                                    class="form-control form-control-sm iva-select"
                                    v-model="form.type_iva"
                                    @change="typePrice"
                                >
                                    <option :value="0">Sin IVA (0%)</option>
                                    <option :value="19">IVA 19%</option>
                                </select>
                            </div>
                        </div>
                    </div>

                    <!-- FILA 3: VALORES CALCULADOS -->
                    <div class="row calculated-fields">
                        <div class="col-lg-3 col-md-6 col-6">
                            <div class="form-group">
                                <label>Valor Iva mayorista</label>
                                <input
                                    class="form-control form-control-sm calculated-input"
                                    type="number"
                                    disabled
                                    v-model.number="form.vm"
                                />
                            </div>
                        </div>

                        <div class="col-lg-3 col-md-6 col-6">
                            <div class="form-group">
                                <label>Valor Iva detal</label>
                                <input
                                    class="form-control form-control-sm calculated-input"
                                    type="number"
                                    disabled
                                    v-model.number="form.vd"
                                />
                            </div>
                        </div>

                        <div class="col-lg-3 col-md-6 col-6">
                            <div class="form-group">
                                <label>Precio mayorista final</label>
                                <input
                                    class="form-control form-control-sm calculated-input"
                                    type="number"
                                    disabled
                                    v-model.number="form.price"
                                />
                            </div>
                        </div>

                        <div class="col-lg-3 col-md-6 col-6">
                            <div class="form-group">
                                <label>Precio de venta final</label>
                                <input
                                    class="form-control form-control-sm calculated-input"
                                    type="number"
                                    disabled
                                    v-model.number="form.price_two"
                                />
                            </div>
                        </div>
                    </div>

                    <!-- BOTONES -->
                    <div class="product-form-actions mt-3">
                        <button
                            v-if="!send"
                            class="btn btn-primary"
                            type="button"
                            disabled
                        >
                            <span
                                class="spinner-border spinner-border-sm"
                                role="status"
                                aria-hidden="true"
                            ></span>
                            Loading...
                        </button>
                        <button
                            v-if="send"
                            :hidden="errors.any()"
                            type="submit"
                            class="btn btn-primary-save"
                        >
                            <img
                                src="/img/arrow-right-from-bracket-solid-full.svg"
                                alt="Guardar"
                                class="btn-icon"
                            />
                            Guardar producto
                        </button>
                        <button
                            type="button"
                            class="btn btn-generate-code"
                            @click="generateCode"
                            :disabled="generatingCode"
                        >
                            <i class="fi fi-refresh"></i>
                            {{
                                generatingCode
                                    ? "Generando..."
                                    : "Generar código"
                            }}
                        </button>
                    </div>
                </form>
            </section>
        </Modal-Resource>
    </div>
</template>

<script>
import { mapState } from "vuex";
import ModalResource from "../utilities/modal.vue";

export default {
    $_veeValidate: {
        validator: "new",
    },

    name: "add",

    components: {
        ModalResource,
    },

    computed: {
        ...mapState(["urlproducts", "categories"]),
    },

    data() {
        return {
            submitted: true,
            send: true,
            generatingCode: false,

            form: {
                id: null,
                code: 0,
                name: "",
                cost: 0,
                categorie_id: null,

                priceSv: 0,
                price_twoSv: 0,

                type_iva: 0,

                vm: 0,
                vd: 0,

                price: 0,
                price_two: 0,
            },
        };
    },

    created() {
        this.getCategorie();
    },

    methods: {
        add(id, url) {
            this.$validator.validate().then((valid) => {
                if (valid) {
                    this.route(id, url);
                }
            });
        },

        async route(id, url) {
            this.send = false;

            try {
                let response;

                if (id) {
                    response = await axios.put(url + "/" + id, this.form);
                } else {
                    response = await axios.post(url, this.form);
                }

                Swal.fire({
                    position: "center",
                    icon: "success",
                    title: response.data.message,
                    showConfirmButton: false,
                    timer: 1500,
                });

                $("#model").modal("hide");

                await this.$store.dispatch("Productproactions");

                this.clear();
            } catch (error) {
                console.error(
                    "Error guardando el producto:",
                    error.response || error
                );

                Swal.fire({
                    icon: "error",
                    title: "Error",
                    text:
                        error.response?.data?.message ||
                        "No fue posible guardar el producto.",
                });
            } finally {
                this.send = true;
            }
        },

        // GENERAR CÓDIGO ALFANUMÉRICO DE 7 CARACTERES
        async generateCode() {
            const characters =
                "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";

            this.generatingCode = true;

            try {
                // Intentar hasta 10 veces para encontrar un código disponible
                for (let attempt = 0; attempt < 10; attempt++) {
                    let code = "";

                    for (let i = 0; i < 7; i++) {
                        const index = Math.floor(
                            Math.random() * characters.length
                        );

                        code += characters.charAt(index);
                    }

                    const response = await axios.get(
                        `/api/products/check-code/${code}`
                    );

                    if (!response.data.exists) {
                        this.form.code = code;
                        this.send = true;

                        await this.$nextTick();

                        return;
                    }
                }

                Swal.fire({
                    icon: "warning",
                    title: "No fue posible generar el código",
                    text: "Intenta nuevamente.",
                });
            } catch (error) {
                console.error("Error generando código:", error);

                Swal.fire({
                    icon: "error",
                    title: "Error",
                    text: "No se pudo verificar la disponibilidad del código.",
                });
            } finally {
                this.generatingCode = false;
            }
        },

        async checkCode() {
            const code = this.form.code ? this.form.code.toString().trim() : "";

            if (code !== "") {
                try {
                    const response = await axios.get(
                        `/api/products/check-code/${code}`
                    );

                    if (response.data.exists) {
                        Swal.fire({
                            icon: "warning",
                            title: "Código duplicado",
                            text: "Este código ya está registrado.",
                            width: "400px",
                            padding: "1.5rem",
                        });

                        this.send = false;
                    } else {
                        this.send = true;
                    }
                } catch (error) {
                    console.error("Error verificando el código:", error);
                }
            }
        },

        getCategorie() {
            this.$store.dispatch("Categorieactions");
        },

        typePrice() {
            const porcentaje = Number(this.form.type_iva) || 0;

            if (porcentaje === 0) {
                this.form.vm = 0;
                this.form.vd = 0;

                this.form.price = Number(this.form.priceSv) || 0;
                this.form.price_two = Number(this.form.price_twoSv) || 0;
            } else {
                this.typeCalculate();
            }
        },

        typeCalculate() {
            const porcentaje = Number(this.form.type_iva) / 100;

            const mayorista = Number(this.form.priceSv) || 0;
            const detal = Number(this.form.price_twoSv) || 0;

            this.form.vm = mayorista * porcentaje;
            this.form.vd = detal * porcentaje;

            this.form.price = mayorista + this.form.vm;
            this.form.price_two = detal + this.form.vd;
        },

        show(row) {
            this.form.id = row.id;
            this.form.code = row.code;
            this.form.name = row.name;

            this.form.cost = parseFloat(row.cost) || 0;

            this.form.priceSv = parseFloat(row.priceSv) || 0;
            this.form.price_twoSv = parseFloat(row.price_twoSv) || 0;

            this.form.price = parseFloat(row.price) || 0;
            this.form.price_two = parseFloat(row.price_two) || 0;

            this.form.type_iva = Number(row.type_iva) || 0;
            this.form.categorie_id = row.idc;

            this.typePrice();

            this.$validator.reset();
            this.send = true;

            $("#model").modal("show");
        },

        clear() {
            this.form = {
                id: null,
                code: 0,
                name: "",
                cost: 0,
                categorie_id: null,

                priceSv: 0,
                price_twoSv: 0,

                type_iva: 0,

                vm: 0,
                vd: 0,

                price: 0,
                price_two: 0,
            };

            this.$validator.reset();

            this.submitted = true;
            this.send = true;
            this.generatingCode = false;
        },
    },
};
</script>
