```html
<template>
    <form method="POST" @submit.prevent="login" autocomplete="off">
        <div class="form-group">
            <label class="login-label">Correo electrónico</label>
            <input
                type="email"
                v-validate="'required|max:40|min:4'"
                class="form-control login-input"
                :class="{
                    'is-invalid': submitted && errors.has('email'),
                }"
                placeholder="Ingresa tu correo"
                v-model="form.email"
                name="email"
            />
            <div
                v-if="submitted && errors.has('email')"
                class="invalid-feedback"
            >
                {{ errors.first("email") }}
            </div>
        </div>

        <div class="form-group">
            <label class="login-label">Contraseña</label>
            <input
                type="password"
                v-model="form.password"
                name="password"
                placeholder="Ingresa tu contraseña"
                v-validate="'required|max:15|min:3'"
                class="form-control login-input"
                :class="{
                    'is-invalid': submitted && errors.has('password'),
                }"
            />
            <div
                v-if="submitted && errors.has('password')"
                class="invalid-feedback"
            >
                {{ errors.first("password") }}
            </div>
        </div>

        <div class="row">
            <div class="col-12" v-if="status">
                <button
                    type="submit"
                    class="btn btn-block login-button"
                    :disabled="errors.any()"
                >
                    <i class="fas fa-sign-in-alt mr-2"></i>
                    Ingresar
                </button>
            </div>

            <div class="col-12" v-else>
                <div class="alert login-loading">
                    <span class="spinner-border spinner-border-sm mr-2"></span>
                    Ingresando al sistema...
                </div>
            </div>
        </div>
        <transition name="fade">
            <div v-if="showWelcome" class="welcome-alert mt-3" role="alert">
                <i class="fas fa-hand-sparkles mr-2"></i>
                ¡Bienvenido! Nos alegra tenerte de vuelta.
            </div>
        </transition>
    </form>
</template>

<script>
export default {
    $_veeValidate: {
        validator: "new",
    },
    name: "login",

    data() {
        return {
            url: "login",
            submitted: true,
            status: true,
            showWelcome: true,
            form: {
                email: null,
                password: null,
            },
        };
    },
    created() {
        setTimeout(() => {
            this.showWelcome = false;
        }, 2000);
    },
    methods: {
        login() {
            this.$validator.validate().then((valid) => {
                if (valid) {
                    this.status = false;

                    axios
                        .post(this.url, this.form)
                        .then((response) => {
                            window.location.replace("/facturas");
                        })
                        .catch((error) => {
                            this.form.password = null;
                            this.status = true;

                            Swal.fire({
                                icon: "error",
                                title: "Oopss...",
                                text: "Verifique las credenciales de ingreso",
                                confirmButtonColor: "#6f42c1",
                            });
                        });
                }
            });
        },
    },
};
</script>
