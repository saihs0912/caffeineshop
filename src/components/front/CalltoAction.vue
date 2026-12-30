<template>
  <div class="col-lg-12 col-md-12 col-sm-12 col-12 order-3 order-md-3 p-4">
    <div class="border-top pt-4">
      <div class="d-flex justify-content-between">
        <h4><i class="bi bi-stars text-warning"></i> 精選推薦</h4>
        <router-link
          to="/shopping"
          @click.prevent="sendNum"
          class="no-underline text-tea-green"
          style="font-size: 0.9rem"
          >查看更多商品 <i class="bi bi-arrow-right-short"></i
        ></router-link>
      </div>
      <div class="d-flex justify-content-center flex-lg-nowrap flex-md-wrap flex-sm-wrap flex-wrap">
        <div class="card cta-box" v-for="(item, i) in ctaFrom.slice(0, 3)" :key="item.id">
          <router-link
            @click="resetNabarIndex"
            v-if="typeof item.id !== 'undefined'"
            class="no-underline"
            style="display: contents"
            :to="{ name: 'product', params: { productId: item.id } }"
          >
            <img :src="ctaFrom[i].imageUrl" class="card-img-top" :alt="ctaFrom[i].title" />
            <div class="card-body d-flex flex-column justify-content-between">
              <p class="card-text text-center fw-bold text-body">
                {{ (i, item.title) }}
              </p>
              <p class="card-text text-center fw-bold text-danger fs-4">{{ (i, item.price) }} 元</p>
            </div>
            <div class="card-footer p-0 border-0 overflow-hidden">
              <button
                :disabled="item.id === status.loadingItem"
                type="button"
                @click="addToCart($http, item.id, 1, 'caffeine', i)"
                class="btn btn-tea-green text-rice-white d-block w-100 rounded-0 py-2"
              >
                <i class="bi bi-cart-fill"></i>
                加入購物車
              </button>
            </div>
          </router-link>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import emitter from '@/methods/emitter'
import { addToCart, getAllProducts } from '@/methods/api'

export default {
  name: 'CalltoAction',
  data() {
    return {
      status: {
        loadingItem: ''
      }
    }
  },
  props: ['ctaFrom'],
  methods: {
    getAllProducts,
    addToCart,
    sendNum() {
      emitter.emit('sendToNavbar', '3')
    },
    resetNabarIndex() {
      emitter.emit('resetIndex')
    }
  }
}
</script>

<style>
.cta-box {
  width: calc(100% / 3);
  margin: 10px 5px 0 5px;
  box-shadow: 0 0.125rem 0.25rem rgba(0, 0, 0, 0.075);
  transition: ease 0.5s;
}
.cta-box:hover {
  box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15);
}
.cta-box:first-child {
  margin-left: 0 !important;
}
.cta-box:last-child {
  margin-right: 0 !important;
}
@media (991px <= width <= 768px) {
  .cta-box {
    width: calc(50% - 5px);
  }
  .cta-box:nth-child(odd) {
    margin: 10px 5px 10px 0 !important;
  }
  .cta-box:nth-child(even) {
    margin: 10px 0 10px 5px !important;
  }
}
@media (width < 768px) {
  .cta-box {
    width: 100%;
    margin: 10px 0 !important;
  }
}
</style>
