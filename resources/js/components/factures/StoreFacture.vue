<template>
    <div class="invoice-container">
        <!-- detailsx -->
        <div class="row">
            <div class="">
                <button
                    type="button"
                    class="btn btn-primary"
                    data-toggle="modal"
                    data-target="#exampleDetail"
                >
                    Productos
                </button>
            </div>

            <div class="table-responsive mt-3">
                <table class="table">
                    <thead>
                        <tr>
                            <th scope="col">Item</th>
                            <th scope="col">Precio</th>
                            <th scope="col">Cant</th>
                            <th scope="col">Sub</th>
                            <th scope="col">
                                <i class="fi fi-dollar"></i>
                            </th>
                            <th scope="col">Total</th>
                            <th>Op</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr
                            v-for="(item, index) in formFacture.dataDetails"
                            :key="index"
                        >
                            <td>
                                {{ item.name }}
                            </td>
                            <td>{{ item.price | currency }}</td>
                            <td>
                                <button
                                    type="button"
                                    @click="decrementDetail(index)"
                                    class="btn bg-danger btn-sm"
                                >
                                    <i class="fi fi-angle-down"></i>
                                </button>
                                {{ item.quantity }}

                                <button
                                    v-if="item.quantity < item.stock"
                                    type="button"
                                    @click="incrementDetail(index)"
                                    class="btn bg-success btn-sm"
                                >
                                    <i class="fi fi-angle-up"></i>
                                </button>
                            </td>
                            <td>
                                {{
                                    (formFacture.dataDetails[index].sub =
                                        item.price * item.quantity) | currency
                                }}
                            </td>
                            <td>
                                <button
                                    v-can="'precio update'"
                                    type="button"
                                    class="btn bg-success"
                                    data-toggle="modal"
                                    data-target="#updateprice"
                                    @click="pricestate(index, item.name)"
                                >
                                    <i class="fi fi-dollar"></i>
                                </button>
                            </td>
                            <td v-if="formFacture.dataDetails[index].disc == 0">
                                {{
                                    (formFacture.dataDetails[index].tot =
                                        onviewTotDetail[index]) | currency
                                }}
                            </td>
                            <td class="bg-info" v-else>
                                {{
                                    (formFacture.dataDetails[index].tot =
                                        onviewTotDetail[index]) | currency
                                }}
                            </td>
                            <td>
                                <button
                                    type="button"
                                    @click="removeDetail(index)"
                                    class="btn bg-danger"
                                >
                                    <i class="fi fi-trash"></i>
                                </button>
                            </td>
                            <!-- edit price and add discount details products -->

                            <!-- end  -->
                        </tr>
                    </tbody>
                </table>

                <!-- MODAL ACTUALIZAR PRECIO -->
                <div
                    class="modal fade"
                    id="updateprice"
                    tabindex="-1"
                    role="dialog"
                    aria-labelledby="updatepriceLabel"
                    aria-hidden="true"
                    data-backdrop="static"
                    data-keyboard="false"
                >
                    <div
                        class="modal-dialog modal-md modal-dialog-centered"
                        role="document"
                    >
                        <div class="modal-content">
                            <!-- HEADER -->
                            <div class="modal-header">
                                <h5 class="modal-title" id="updatepriceLabel">
                                    <i
                                        class="fi fi-dollar text-primary mr-2"
                                    ></i>
                                    Actualizar precio
                                </h5>

                                <button
                                    type="button"
                                    class="close"
                                    data-dismiss="modal"
                                    aria-label="Cerrar"
                                >
                                    <span aria-hidden="true">&times;</span>
                                </button>
                            </div>

                            <!-- BODY -->
                            <div class="modal-body">
                                <div v-if="tabledark">
                                    <!-- OTRO PRECIO -->
                                    <div class="form-group">
                                        <label>Otro precio</label>

                                        <currency-input
                                            name="precio"
                                            id="precio"
                                            v-validate="{
                                                required: true,
                                                min_value: 0,
                                            }"
                                            :class="{
                                                'is-invalid':
                                                    submitted &&
                                                    errors.has('precio'),
                                            }"
                                            v-currency="{
                                                currency: 'USD',
                                                precision: 0,
                                                locale: 'en',
                                            }"
                                            v-model="price[pindex]"
                                            @change="updatePrice(pindex)"
                                            class="form-control"
                                        />

                                        <small
                                            v-if="
                                                submitted &&
                                                errors.has('precio')
                                            "
                                            class="text-danger"
                                        >
                                            {{ errors.first("precio") }}
                                        </small>
                                    </div>

                                    <!-- DESCUENTO -->
                                    <div class="form-group">
                                        <label>Descuento</label>

                                        <currency-input
                                            name="descuento"
                                            id="descuento"
                                            v-validate="{
                                                required: true,
                                                min_value: 0,
                                                max_value: formFacture
                                                    .dataDetails[pindex]
                                                    ? formFacture.dataDetails[
                                                          pindex
                                                      ].sub
                                                    : 0,
                                            }"
                                            :class="{
                                                'is-invalid':
                                                    submitted &&
                                                    errors.has('descuento'),
                                            }"
                                            v-model="discDetail[pindex]"
                                            @keyup="calculateDisc()"
                                            class="form-control"
                                            v-currency="{
                                                currency: 'USD',
                                                precision: 0,
                                                locale: 'en',
                                            }"
                                        />

                                        <small
                                            v-if="
                                                submitted &&
                                                errors.has('descuento')
                                            "
                                            class="text-danger"
                                        >
                                            {{ errors.first("descuento") }}
                                        </small>
                                    </div>
                                </div>
                            </div>

                            <!-- FOOTER -->
                            <div class="modal-footer">
                                <button
                                    type="button"
                                    class="btn btn-secondary"
                                    data-dismiss="modal"
                                    @click="calculateEfecty()"
                                >
                                    <i class="fi fi-caret-left"></i>
                                    Regresar
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- facture main -->
        <form
            method="POST"
            @submit.enter.prevent="addFacture()"
            autocomplete="off"
            onKeyPress="if(event.keyCode == 13) event.returnValue = false;"
        >
            <div class="row mt-3">
                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for>Venta</label>
                        <select
                            class="form-control form-control-sm"
                            v-model="type_sale"
                            required
                            @change="typeSale()"
                        >
                            <option value="1">Mayorista</option>
                            <option value="0">Detal</option>
                        </select>
                    </div>
                </div>
                <div class="col-lg-4 col-6">
                    <div class="form-group">
                        <label>Cliente</label>
                        <v-select
                            :options="clientsactive"
                            v-model="formFacture.client_id"
                            :reduce="(clients) => clients.id"
                            label="fullname"
                        >
                            <template #search="{ attributes, events }">
                                <input
                                    class="vs__search"
                                    :required="!formFacture.client_id"
                                    v-bind="attributes"
                                    v-on="events"
                                />
                            </template>
                        </v-select>
                    </div>
                </div>
                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for>Subtotal</label>
                        <currency-input
                            disabled
                            :value="onViewSub"
                            class="form-control form-control-sm"
                            v-currency="{
                                currency: 'USD',
                                precision: 0,
                                locale: 'en',
                            }"
                        />
                    </div>
                </div>

                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for>Descuento</label>
                        <currency-input
                            disabled
                            v-model.number="formFacture.disc"
                            class="form-control form-control-sm"
                            v-currency="{
                                currency: 'USD',
                                precision: 0,
                                locale: 'en',
                            }"
                            @keyup="equalsTot()"
                        />
                    </div>
                </div>
                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for>Total</label>
                        <currency-input
                            disabled
                            class="form-control form-control-sm"
                            :value="onViewTot"
                            v-currency="{
                                currency: 'USD',
                                precision: 0,
                                locale: 'en',
                            }"
                        />
                    </div>
                </div>
            </div>
            <div class="row mt-3">
                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for>Efectivo</label>
                        <currency-input
                            name="efectivo"
                            id="efectivo"
                            required
                            v-validate="{
                                required: true,
                                min_value: 0,
                                max_value: onViewTot,
                            }"
                            :class="{
                                'is-invalid':
                                    submitted && errors.has('efectivo'),
                            }"
                            v-model="formFacture.efecty"
                            @keyup="equalsTot()"
                            class="form-control form-control-sm"
                            v-currency="{
                                currency: 'USD',
                                precision: 0,
                                locale: 'en',
                            }"
                        />
                    </div>
                </div>
                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for>Otros</label>
                        <input
                            class="form-control form-control-sm"
                            type="number"
                            v-model.number="formFacture.other"
                            disabled
                        />
                    </div>
                </div>
                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label>Vendedor</label>
                        <v-select
                            :options="users"
                            v-model="formFacture.user"
                            :reduce="(users) => users.id"
                            label="name"
                        >
                            <template #search="{ attributes, events }">
                                <input
                                    class="vs__search"
                                    :required="!formFacture.user"
                                    v-bind="attributes"
                                    v-on="events"
                                />
                            </template>
                        </v-select>
                    </div>
                </div>

                <div v-if="formFacture.other > 0" class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for="my-select">Banco</label>
                        <select
                            v-model="formFacture.type_sale"
                            class="form-control form-control-sm"
                            required
                        >
                            <option
                                v-for="(item, index) in moneySingle"
                                :key="index"
                                :value="item.name"
                            >
                                {{ item.name }}
                            </option>
                        </select>
                    </div>
                </div>
                <div v-else></div>
                <div class="col-6 col-lg-2">
                    <div class="form-group">
                        <label for="status">Estado</label>
                        <select
                            class="form-control form-control-sm"
                            v-model="formFacture.status"
                        >
                            <option value="1">Pagado</option>
                            <option value="0">Pendiente</option>
                        </select>
                    </div>
                </div>

                <div class="col-lg-2 col-12">
                    <div class="form-group">
                        <label for>Whatsapp</label>
                        <input
                            type="number"
                            class="form-control form-control-sm"
                            v-model.number="formFacture.phonef"
                            name="whatsapp"
                        />
                    </div>
                </div>
            </div>

            <div class="row">
                <div class="col-lg-12">
                    <label for>Observación</label>
                    <textarea
                        class="form-control"
                        v-model="formFacture.note"
                        id="observación"
                        name="observación"
                        rows="2"
                        placeholder="Añade una observación."
                    ></textarea>
                </div>
            </div>

            <div class="row align-items-center sale-actions">
                <!-- Botón procesando -->
                <div v-if="!send" class="col-auto">
                    <button class="btn btn-loading-sale" type="button" disabled>
                        <span
                            class="spinner-border spinner-border-sm mr-1"
                            role="status"
                            aria-hidden="true"
                        ></span>
                        Procesando...
                    </button>
                </div>

                <!-- Acciones de venta -->
                <template
                    v-if="
                        send &&
                        formFacture.dataDetails.length != 0 &&
                        onViewSub >= formFacture.disc
                    "
                >
                    <div class="col-auto">
                        <button
                            type="submit"
                            :disabled="errors.any()"
                            class="btn btn-save-sale"
                        >
                            <i class="fas fa-save mr-1"></i>
                            Guardar venta
                        </button>
                    </div>

                    <div class="col-auto">
                        <button
                            type="button"
                            disabled
                            class="btn btn-products-sale"
                        >
                            <i class="fas fa-box mr-1"></i>
                            Productos {{ sumProducts }}
                        </button>
                    </div>
                </template>
            </div>
        </form>
        <!-- modal details products-->
        <div
            class="modal fade"
            data-backdrop="static"
            data-keyboard="false"
            id="exampleDetail"
            tabindex="-1"
            aria-labelledby="exampleModalLabel"
            aria-hidden="true"
        >
            <div class="modal-dialog">
                <div class="modal-content">
                    <div class="modal-header">
                        <h5 class="modal-title" id="exampleModalLabel">
                            Detalle de factura
                        </h5>
                        <!-- <div>
                            <button
                                @click="calculateEfecty()"
                                type="button"
                                class="btn btn-danger btn-sm"
                                data-dismiss="modal"
                            >
                                <i class="fi fi-close-a"></i>
                            </button>
                        </div> -->
                    </div>
                    <div class="modal-body">
                        <div class="form-group">
                            <input
                                type="text"
                                class="form-control"
                                v-model="filters"
                                placeholder="Buscar productos"
                            />
                        </div>

                        <!-- modal details products  -->

                        <div class="row mt-3">
                            <div class="col-12">
                                <div class="product-selection-table">
                                    <div class="table-responsive">
                                        <table class="table">
                                            <thead>
                                                <tr>
                                                    <th>Producto</th>
                                                    <th>Precio</th>
                                                    <th class="text-center">
                                                        Acción
                                                    </th>
                                                </tr>
                                            </thead>

                                            <tbody>
                                                <tr
                                                    v-for="(
                                                        item, index
                                                    ) in paginatedProducts"
                                                    :key="'t' + item.id"
                                                    @click="
                                                        addRow(
                                                            item,
                                                            (currentPage - 1) *
                                                                pageSize +
                                                                index
                                                        )
                                                    "
                                                    class="product-row"
                                                >
                                                    <!-- PRODUCTO -->
                                                    <td>
                                                        <div
                                                            class="product-name"
                                                        >
                                                            <span>{{
                                                                item.name
                                                            }}</span>
                                                        </div>
                                                    </td>

                                                    <!-- PRECIO -->
                                                    <td>
                                                        $<strong
                                                            class="product-price"
                                                        >
                                                            {{
                                                                (type_sale === 1
                                                                    ? item.price
                                                                    : item.price_two)
                                                                    | currency
                                                            }}
                                                        </strong>
                                                    </td>

                                                    <!-- ACCIÓN -->
                                                    <td class="text-center">
                                                        <button
                                                            type="button"
                                                            class="btn btn-add-product"
                                                            @click.stop="
                                                                addRow(
                                                                    item,
                                                                    (currentPage -
                                                                        1) *
                                                                        pageSize +
                                                                        index
                                                                )
                                                            "
                                                        >
                                                            <i
                                                                class="fi fi-plus"
                                                            ></i>
                                                            Agregar
                                                        </button>
                                                    </td>
                                                </tr>

                                                <!-- SIN RESULTADOS -->
                                                <tr
                                                    v-if="
                                                        filteredList.length ===
                                                        0
                                                    "
                                                >
                                                    <td
                                                        colspan="4"
                                                        class="text-center py-4"
                                                    >
                                                        <i
                                                            class="fi fi-search"
                                                        ></i>
                                                        No se encontraron
                                                        productos.
                                                    </td>
                                                </tr>
                                            </tbody>
                                        </table>
                                    </div>

                                    <!-- PAGINACIÓN -->
                                    <div
                                        class="product-pagination"
                                        v-if="totalProductPages > 1"
                                    >
                                        <div class="pagination-info">
                                            Página {{ currentPage }} de
                                            {{ totalProductPages }}
                                            <span>
                                                ({{ filteredList.length }}
                                                productos)
                                            </span>
                                        </div>

                                        <div class="pagination-buttons">
                                            <button
                                                type="button"
                                                class="pagination-btn"
                                                :disabled="currentPage === 1"
                                                @click="
                                                    changeProductPage(
                                                        currentPage - 1
                                                    )
                                                "
                                            >
                                                <i class="fi fi-angle-left"></i>
                                            </button>

                                            <button
                                                v-for="page in visibleProductPages"
                                                :key="'page-' + page"
                                                type="button"
                                                class="pagination-btn"
                                                :class="{
                                                    active:
                                                        currentPage === page,
                                                }"
                                                @click="changeProductPage(page)"
                                            >
                                                {{ page }}
                                            </button>

                                            <button
                                                type="button"
                                                class="pagination-btn"
                                                :disabled="
                                                    currentPage ===
                                                    totalProductPages
                                                "
                                                @click="
                                                    changeProductPage(
                                                        currentPage + 1
                                                    )
                                                "
                                            >
                                                <i
                                                    class="fi fi-angle-right"
                                                ></i>
                                            </button>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- end -->
                    </div>
                    <div class="modal-footer">
                        <button
                            @click="calculateEfecty()"
                            type="button"
                            class="btn btn-danger"
                            data-dismiss="modal"
                        >
                            <i class="fi fi-close-a"></i>
                        </button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
<script>
import { mapState } from "vuex";
import date_facture from "../../mixins/dateFacture";
export default {
    $_veeValidate: {
        validator: "new",
    },
    name: "add",
    components: {},

    data() {
        return {
            statusselect: false,
            numberingRanges: [],
            divproduct: false,
            pindex: 0,
            pname: "",
            tabledark: false,
            actions: "Factureactions",
            submitted: true,
            send: true,
            sendproduct: true,
            totalPages: 1,
            currentPage: 1,
            filters: "",
            type_sale: 1,
            discDetail: [],
            //fictyUpdate
            price: [],
            //
            //

            product: {
                name: "",
                price: 0,
                price_two: 0,
                cost: 0,
            },
            currentPage: 1,
            pageSize: 3, //paginate details products
            formFacture: {
                id: 0,
                client_id: 1,
                sub: 0,
                disc: 0,
                tot: 0,
                efecty: null,
                other: 0,
                note: "",
                status: 1,
                user: 1,
                type_sale: 1,
                numbering_range_id: 1,
                phonef: 0,
                dataDetails: [],
            },
            fac_int: 1,
            quantitydoc: 20,
        };
    },
    mixins: [date_facture],

    created() {
        this.getData();
        this.formFacture.type_sale = "Bancolombia";
        this.$store.dispatch("Useractions");
        this.$store.dispatch("MoneySigleactions");
    },
    computed: {
        ...mapState([
            "urlfactures",
            "urlproducts",
            "users",
            "clientsactive",
            "products",
            "moneySingle",
        ]),
        paginatedProducts() {
            const start = (this.currentPage - 1) * this.pageSize;

            return this.filteredList.slice(start, start + this.pageSize);
        },

        totalProductPages() {
            return Math.max(
                1,
                Math.ceil(this.filteredList.length / this.pageSize)
            );
        },
        visibleProductPages() {
            const pages = [];
            const start = Math.max(1, this.currentPage - 2);
            const end = Math.min(this.totalProductPages, this.currentPage + 2);

            for (let page = start; page <= end; page++) {
                pages.push(page);
            }

            return pages;
        },

        filteredList() {
            return this.products.filter((products) => {
                return products.name
                    .toLowerCase()
                    .includes(this.filters.toLowerCase());
            });
        },
        onViewSub() {
            let subtot = 0;
            this.formFacture.dataDetails.map((data) => {
                subtot = subtot + data.quantity * data.price;
            });
            return subtot;
        },
        sumProducts() {
            let tot = 0;
            this.formFacture.dataDetails.map((data) => {
                tot = parseInt(tot) + parseInt(data.quantity);
            });
            return tot;
        },
        onViewTot() {
            let sub = this.onViewSub;
            let disc = this.formFacture.disc;
            if (sub >= disc) {
                let tot = parseInt(sub) - parseInt(disc);
                return tot;
            }
        },
        onviewTotDetail() {
            let tot = [];
            for (let i = 0; i < this.formFacture.dataDetails.length; i++) {
                tot[i] =
                    this.formFacture.dataDetails[i].sub - this.discDetail[i];
            }
            return tot;
        },
    },
    watch: {
        filteredList() {
            this.currentPage = 1;
        },
    },
    methods: {
        changeProductPage(page) {
            if (page < 1 || page > this.totalProductPages) {
                return;
            }

            this.currentPage = page;
        },
        async addFacture() {
            //agregando valores calculados fuction en el form
            this.formFacture.sub = this.onViewSub;
            this.formFacture.tot = this.onViewTot;
            this.send = false;
            if (this.formFacture.other == 0) {
                this.formFacture.type_sale = 1;
            }

            let response = await axios.post(this.urlfactures, this.formFacture);
            try {
                this.getList();
                this.$store.dispatch("Productactions", 1);

                Swal.fire({
                    position: "center-start",
                    icon: "success",
                    title: `${response.data.message}`,
                    showConfirmButton: false,
                    timer: 1500,
                });

                this.tabledark = false;
                this.send = true;
                // this.enviarfac(idfd);
                this.clear();
            } catch (error) {
                console.log(error.response);
            }
        },

        getData() {
            this.$store.dispatch("ClientActiveactions");
            this.$store.dispatch("Productactions", 1);
        },
        async addProduct() {
            this.sendproduct = false;
            this.product.price_two = this.product.price + 10000;
            let response = await axios.post(this.urlproducts, this.product);
            try {
                Swal.fire({
                    position: "center-start",
                    title: `${response.data.message}`,
                    showConfirmButton: false,
                    timer: 1000,
                });
                this.$store.dispatch("Productactions", 1);
                this.product.name = "";
                this.product.price = 0;
                this.divproduct = false;
                this.sendproduct = true;
            } catch (error) {
                console.log(error.response);
            }
        },
        addRow(row, index) {
            console.log(this.type_sale);
            Swal.fire({
                position: "center-start",
                icon: "success",
                title: `el producto ${row.name} se agregó`,
                showConfirmButton: false,
                timer: 400,
            });
            let price = 0;
            if (this.type_sale == 1) {
                price = row.price;
            } else {
                price = row.price_two;
            }
            price = parseFloat(price);
            this.formFacture.dataDetails.push({
                product_id: row.id,
                name: row.name,
                price: price,
                quantity: 1,
                stock: row.stock,
                sub: 0,
                disc: 0,
                tot: 0,
            });

            //para cuandro se agregue a la lista del detalle el descuento tome valor 0
            for (let i = 0; i < this.formFacture.dataDetails.length; i++) {
                this.discDetail[i] = 0;
            }
            this.ProductRowUnique();
        },
        ProductRowUnique() {
            const cartProduct = this.formFacture.dataDetails.reduce(
                (acum, valueActuality) => {
                    const elementTrue = acum.find(
                        (element) =>
                            element.product_id === valueActuality.product_id
                    );
                    if (elementTrue) {
                        return acum.map((element) => {
                            if (
                                element.product_id === valueActuality.product_id
                            ) {
                                return {
                                    ...element,
                                    quantity:
                                        element.quantity +
                                        valueActuality.quantity,
                                };
                            }

                            return element;
                        });
                    }

                    return [...acum, valueActuality];
                },
                []
            );
            this.formFacture.dataDetails = cartProduct;
        },

        calculateDisc() {
            let totDisc = 0;
            for (let i = 0; i < this.formFacture.dataDetails.length; i++) {
                totDisc = parseInt(totDisc + this.discDetail[i]);
                this.formFacture.dataDetails[i].disc = this.discDetail[i];
            }

            this.formFacture.disc = totDisc;
        },

        clear() {
            this.formFacture.id = 0;
            this.formFacture.client_id = 1;
            this.formFacture.sub = 0;
            this.formFacture.disc = 0;
            this.formFacture.tot = 0;
            this.formFacture.efecty = 0;
            this.formFacture.other = 0;
            this.formFacture.note = "";
            this.formFacture.status = 1;
            this.formFacture.user = 1;
            this.formFacture.type_sale = "Bancolombia";
            this.formFacture.dataDetails = [];
            this.formFacture.phonef = 0;
            this.price = [];
            this.fac_int = 1;
        },
        typeSale() {
            if (this.type_sale == 1) {
                this.type_sale = 1;
                Swal.fire({
                    position: "center",
                    icon: "success",
                    title: "Usted ha escogido venta mayorista",
                    showConfirmButton: true,
                });
            } else {
                this.type_sale = 0;
                Swal.fire({
                    position: "center",
                    icon: "success",
                    title: "Usted ha escogido venta al detal",
                    showConfirmButton: true,
                });
            }
        },
        incrementDetail(index) {
            this.formFacture.dataDetails[index].quantity++;
            this.calculateEfecty();
        },
        decrementDetail(index) {
            let num = this.formFacture.dataDetails[index].quantity;
            if (num != 1) {
                this.formFacture.dataDetails[index].quantity--;
            }
            this.calculateEfecty();
        },
        updatePrice(index) {
            this.formFacture.dataDetails[index].price = this.price[index];
        },

        removeDetail(index) {
            this.formFacture.dataDetails.splice(index, 1);
            this.calculateEfecty();
        },
        equalsTot() {
            this.formFacture.other = this.onViewTot - this.formFacture.efecty;
        },
        calculateEfecty() {
            this.formFacture.efecty = this.onViewTot;
            this.formFacture.other = 0;
            this.filters = "";
            this.tabledark = false;
        },
        pricestate(index, name) {
            this.tabledark = true;
            this.pindex = index;
            this.pname = name;
        },
    },
};
</script>
