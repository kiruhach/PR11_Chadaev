<template>
  <div class="products-page">

    <div class="filters">
      <input
        v-model="search"
        placeholder="Поиск..."
        @input="updateURL"
        class="filter-input"
      >
      <input
        v-model.number="minPrice"
        type="number"
        placeholder="Мин. цена"
        @input="updateURL"
        class="filter-input"
      >
    </div>

    <div class="products-grid">
      <div
        v-for="product in displayedProducts"
        :key="product.id"
        class="product-card"
      >
        <h3>{{ product.title }}</h3>
        <p class="price">{{ product.price }} ₽</p>
        <p class="id">ID: {{ product.id }}</p>
      </div>
    </div>

    <div class="pagination">
      <button
        @click="changePage(1)"
        :disabled="currentPage === 1"
        class="page-btn"
      >
        Первая
      </button>
      
      <button
        @click="changePage(currentPage - 1)"
        :disabled="currentPage === 1"
        class="page-btn"
      >
        Назад
      </button>

      <button
        v-for="page in visiblePages"
        :key="page"
        @click="changePage(page)"
        :class="['page-btn', { active: currentPage === page }]"
      >
        {{ page }}
      </button>

      <button
        @click="changePage(currentPage + 1)"
        :disabled="currentPage === totalPages"
        class="page-btn"
      >
        Вперёд 
      </button>
      
      <button
        @click="changePage(totalPages)"
        :disabled="currentPage === totalPages"
        class="page-btn"
      >
        Последняя
      </button>
    </div>

    <!-- Информация -->
    <div class="info">
      <p>Страница {{ currentPage }} из {{ totalPages }}</p>
      <p>Товаров: {{ displayedProducts.length }} из {{ filteredProducts.length }}</p>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';

export default {
  name: 'Products',
  setup() {
    const route = useRoute()
    const router = useRouter()

    const allProducts = ref([])
    const search = ref('')
    const minPrice = ref(0)
    const currentPage = ref(1)
    const itemsPerPage = 10

    const generateProducts = () => {
      const products = []
      for (let i = 1; i <= 150; i++) {
        products.push({
          id: i,
          title: `Товар ${i}`,
          price: Math.floor(50 + i * 10)
        })
      }
      allProducts.value = products
    }

    const filteredProducts = computed(() => {
      return allProducts.value.filter(product => {
        const matchesSearch = product.title.toLowerCase().includes(search.value.toLowerCase())
        const matchesPrice = product.price >= minPrice.value
        return matchesSearch && matchesPrice
      })
    })

    const totalPages = computed(() => {
      return Math.ceil(filteredProducts.value.length / itemsPerPage)
    })

    const displayedProducts = computed(() => {
      const start = (currentPage.value - 1) * itemsPerPage
      const end = start + itemsPerPage
      return filteredProducts.value.slice(start, end)
    })

    const visiblePages = computed(() => {
      const pages = []
      const total = totalPages.value
      let start = Math.max(1, currentPage.value - 2)
      let end = Math.min(total, currentPage.value + 2)

      for (let i = start; i <= end; i++) {
        pages.push(i)
      }
      return pages
    })


    const changePage = (page) => {
      if (page >= 1 && page <= totalPages.value) {
        currentPage.value = page
        updateURL()
      }
    }

    const updateURL = () => {
      const query = {}
      if (search.value) query.search = search.value
      if (minPrice.value > 0) query.minPrice = minPrice.value
      if (currentPage.value > 1) query.page = currentPage.value

      router.replace({ query })
    }

    const readURLParams = () => {
      search.value = route.query.search || ''
      minPrice.value = Number(route.query.minPrice) || 0
      currentPage.value = Number(route.query.page) || 1
    }

    watch(() => route.query, () => {
      readURLParams()
    })

    onMounted(() => {
      generateProducts()
      readURLParams()
    })

    return {
      search,
      minPrice,
      displayedProducts,
      filteredProducts,
      currentPage,
      totalPages,
      visiblePages,
      changePage,
      updateURL
    }
  }
}
</script>