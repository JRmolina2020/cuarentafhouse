<template>
    <div>
        <!-- BOTÓN ABRIR -->
        <button
            type="button"
            @click="$emit('clear')"
            class="btn btn-primary"
            data-toggle="modal"
            data-target="#model"
        >
            <slot name="titlebutton"></slot>
        </button>

        <!-- MODAL -->
        <div
            class="modal fade"
            id="model"
            tabindex="-1"
            role="dialog"
            data-backdrop="static"
            data-keyboard="false"
        >
            <div :class="['modal-dialog ', sone]" role="document">
                <div class="modal-content">
                    <!-- HEADER -->
                    <div class="modal-header">
                        <div class="modal-heading">
                            <div class="modal-icon">
                                <i class="fi fi-wallet"></i>
                            </div>

                            <div>
                                <h5 class="modal-title">
                                    <slot name="title"></slot>
                                </h5>

                                <small class="modal-subtitle">
                                    <slot name="subtitle"></slot>
                                </small>
                            </div>
                        </div>

                        <slot name="closebtn"></slot>
                    </div>

                    <!-- BODY -->
                    <div class="modal-body">
                        <slot name="body"></slot>
                    </div>

                    <!-- FOOTER -->
                    <slot name="buttonsmodal"></slot>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    name: "modalresource",

    props: {
        sone: String,
    },

    data() {
        return {};
    },
};
</script>
