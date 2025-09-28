<template>
  <div class="container text-center">
    <!-- Hero Section -->
    <div class="position-relative banner-container">
      <img
        :src="HeroSection"
        alt="banner_masterburguer"
        class="img-fluid rounded banner"
      />
      <img
        :src="Logo"
        alt="logo_masterburguer"
        class="img-fluid rounded-circle logo-position shadow"
      />
    </div>

    <h3 class="fw-bold mt-5">MasterBurguer</h3>

    <div class="mb-3">
      <span class="badge bg-success me-2">Aberto</span>
      <span class="badge bg-secondary">Fechado</span>
    </div>

    <p class="mb-3 text-muted">
      <i class="fa-solid fa-clock me-2"></i>
      0-70 min |
      <button
        class="btn btn-sm btn-dark"
        data-bs-toggle="modal"
        data-bs-target="#masterModal"
      >
        Ver mais
      </button>
    </p>

    <div class="modal fade" id="masterModal" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg modal-dialog-centered">
        <div class="modal-content">
          <div class="modal-header position-relative p-0 border-0">
            <img
              :src="HeroSection"
              alt="banner_masterburguer"
              class="img-fluid rounded-top banner"
            />
            <img
              :src="Logo"
              alt="logo_masterburguer"
              class="img-fluid rounded-circle logo-position shadow"
            />
            <button
              type="button"
              class="btn btn-dark position-absolute top-0 start-0 m-3"
              data-bs-dismiss="modal"
            >
              <i class="fa-solid fa-arrow-left"></i>
            </button>
          </div>

          <div class="modal-body text-start pt-5">
            <h4 class="fw-bold text-center">MasterBurguer</h4>
            <p class="text-muted mb-3 text-center">
              <i class="fa-solid fa-clock me-2"></i>0-70 min
            </p>

            <h5>Opções de entrega</h5>
            <div class="d-flex justify-content-center gap-3 mb-3">
              <div
                class="border border-dark rounded p-3 text-center flex-fill w-50"
              >
                <i class="fa-solid fa-motorcycle fa-2x mb-2"></i>
                <p class="mb-0">Delivery</p>
              </div>

              <div
                class="border border-dark rounded p-3 text-center flex-fill w-50"
              >
                <i class="fa-solid fa-bag-shopping fa-2x mb-2"></i>
                <p class="mb-0">Retirada</p>
              </div>
            </div>

            <!-- Localização -->
            <h5>Localização</h5>
            <div class="mb-3">
              <iframe
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d63212.496950322085!2d-34.9924295262089!3d-8.021497983619817!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x7ab19d083b22fbf%3A0x6288d6ca9ab8fcec!2sYankee%20Burger!5e0!3m2!1spt-BR!2sbr!4v1759072650569!5m2!1spt-BR!2sbr"
                width="100%"
                height="250"
                style="border: 0"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="rounded"
              >
              </iframe>
              <p class="mt-2">
                <i class="fa-solid fa-location-dot"></i> R. Regueira Costa, 70 -
                Rosarinho, Recife - PE, 52041-050
              </p>
            </div>

            <hr />

            <h5>Telefone</h5>
            <p class="mb-3">
              <i class="fa-solid fa-phone"></i> (11) 99999-9999
            </p>

            <hr />

            <h5>Horário de funcionamento</h5>
            <ul class="list-unstyled mb-3">
              <li><strong>DOM</strong>: 16:30 - 22:00</li>
              <li>SEG: 16:30 - 22:00</li>
              <li>TER: 16:30 - 22:00</li>
              <li>QUA: 16:30 - 22:00</li>
              <li>QUI: 16:30 - 22:00</li>
              <li>SEX: 16:30 - 23:00</li>
              <li>SAB: 16:30 - 23:00</li>
            </ul>

            <hr />

            <h5>Formas de pagamento</h5>
            <p>
              <strong>Pagamento online:</strong>
              <span class="badge bg-secondary px-4 mx-1">Pix</span>
            </p>
            <p>
              <strong>Na entrega:</strong>
              <span class="badge bg-secondary mx-1 px-4">Dinheiro</span>
              <span class="badge bg-secondary me-1 px-4">
                Cartão de débito
              </span>
              <span class="badge bg-secondary me-1 px-4"
                >Cartão de crédito</span
              >
              <span class="badge bg-secondary me-1 px-4">Vale refeição</span>
              <span class="badge bg-secondary me-1 px-4">Pix manual</span>
              <span class="badge bg-secondary me-1 px-4">Alelo</span>
              <span class="badge bg-secondary me-1 px-4">Refeição</span>
              <span class="badge bg-secondary me-1 px-4"
                >Ticket Restaurante</span
              >
            </p>

            <hr>

            <p class="text-muted mt-3 text-center">
              Razão Social: Restaurante La Brasa Ltda <br> CNPJ: 39.663.743/0001-87
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import HeroSection from "@/assets/banner_hero_section.png";
import Logo from "@/assets/logo.png";
</script>

<style scoped>
.banner {
  width: 100%;
  max-height: 300px;
  object-fit: cover;
}

.logo-position {
  position: absolute;
  left: 50%;
  bottom: -40px;
  transform: translateX(-50%);
  width: 100px;
  height: 100px;
  object-fit: cover;
  border: 3px solid white;
}

.modal-header {
  padding-bottom: 60px;
}
</style>
