<template>
  <div>
    <nav class="navbar">
      <div class="container">
        <a class="navbar-brand">
          <button
            class="btn btn-outline-dark"
            type="button"
            data-bs-toggle="offcanvas"
            data-bs-target="#offcanvasExample"
            aria-controls="offcanvasExample"
          >
            <i class="fa-solid fa-bars"></i>
          </button>
        </a>

        <form class="d-flex" role="search" @submit.prevent>
          <div v-if="search" class="input-group">
            <input
              ref="searchInput"
              class="form-control search-input"
              type="search"
              placeholder="Faça a sua busca.."
              aria-label="Search"
            />
            <button
              class="btn btn-dark"
              type="button"
              @click="search = false"
            >
              <i class="fa-solid fa-xmark"></i>
            </button>
          </div>
          <div v-else>
            <button
              class="btn btn-dark text-white rounded"
              type="button"
              @click="toggleSearch"
            >
              <i class="fa-solid fa-magnifying-glass"></i>
            </button>
          </div>
        </form>
      </div>
    </nav>

    <SideBar />
  </div>
</template>

<script>
import { ref, nextTick } from "vue";
import SideBar from "./SideBar.vue";

export default {
  name: "Header",
  components: {
    SideBar,
  },
  setup() {
    const search = ref(false);
    const searchInput = ref(null);

    const toggleSearch = () => {
      search.value = !search.value;
      if (search.value) {
        nextTick(() => {
          searchInput.value.focus();
        });
      }
    };

    return {
      search,
      searchInput,
      toggleSearch,
    };
  },
};
</script>

<style>
input.search-input:focus {
  outline: none;
  box-shadow: none;
}
</style>
