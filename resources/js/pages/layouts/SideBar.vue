<template>
  <div
    class="offcanvas offcanvas-start"
    tabindex="-1"
    id="offcanvasExample"
    aria-labelledby="offcanvasExampleLabel"
  >
    <div class="offcanvas-header">
      <h5 class="offcanvas-title" id="offcanvasExampleLabel">MasterBurguer</h5>
      <button
        type="button"
        class="btn-close"
        data-bs-dismiss="offcanvas"
        aria-label="Close"
      ></button>
    </div>
    <hr />
    <div class="offcanvas-body">
      <div class="d-flex flex-column align-items-start gap-2">
        <Link href="#" class="text-decoration-none text-dark fs-5"><i class="fa-solid fa-arrow-right-to-bracket me-2"></i> Entrar</Link>
        <Link href="#" class="text-decoration-none text-dark fs-5"><i class="fa-solid fa-utensils me-2"></i> Cardápio</Link>
        <Link href="#" class="text-decoration-none text-dark fs-5"><i class="fa-solid fa-tag me-2"></i> Cupons de desconto</Link>
        <Link href="#" class="text-decoration-none text-dark fs-5"><i class="fa-solid fa-circle-info me-2"></i> Sobre nós</Link>
        <Link href="#" class="text-decoration-none text-dark fs-5"><i class="fa-solid fa-house me-2"></i> Lojas</Link>
      </div>
    </div>
    <div class="offcanvas-footer">
        <div class="text-center">
            <h6>Desenvolvidor por <a href="https://paulobarbosadev.tech" class="text-decoration-none" target="_blank">&copy; Paulo Barbosa</a></h6>
        </div>
    </div>
  </div>
</template>

<script>
import { Link } from "@inertiajs/vue3";
export default {
  components: {
    Link,
  },
};
</script>

<style>
</style>
