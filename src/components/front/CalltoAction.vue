<template>
  <div class="col-lg-12 col-md-12 col-sm-12 col-12 order-3 order-md-3 p-4">
    <div class="border-top pt-4">
      <div class="d-flex justify-content-between">
        <h4><i class="bi bi-stars text-warning"></i> 精選推薦</h4>
        <a href="#" class="no-underline text-tea-green" style="font-size: 0.9rem"
          >查看更多商品 <i class="bi bi-arrow-right-short"></i
        ></a>
      </div>
      <div class="d-flex justify-content-center flex-lg-nowrap flex-md-wrap flex-sm-wrap flex-wrap">
        <div class="card cta-box" v-for="(item, i) in ctaFrom.slice(0, 3)" :key="item.id">
          <router-link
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
                type="button"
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
import { addToCart, getAllProducts } from '@/methods/api'

export default {
  name: 'CalltoAction',
  data() {
    return {
      productList: [],
      ctaCoffee: [
        {
          藍山咖啡豆: '-ObWmANo_cgDc4z7PBOs',
          藍山No1: '-ObWxjKuvTC37Obhx0bb',
          濾掛式藍山咖啡: '-Od9e3MZCivzSWa1DyrO'
        },
        {
          曼特寧咖啡豆: '-ObX1YXTDV-zVCR9T6p0',
          '淺烘焙 濾掛式曼特寧咖啡': '-OcjNz2GlqKbvkBIc2qh',
          藍山曼特寧咖啡豆禮盒: '-Od9_XClTBqqBe0w0RKO'
        },
        {
          耶加雪菲: ''
        },
        {
          哥倫比亞咖啡豆: '-OcjFqGeboXrIydvhP2f'
        },
        {
          巴西咖啡豆: '-OcixgEpXHW3h-bwVCyz',
          濾掛式巴西咖啡: '-Od9fUDe8SjweNJG_hWh'
        },
        {
          美式綜合咖啡豆: '-O_R5KeJCVDR2US5cAnM'
        }
      ],
      ctaTea: [
        {
          日本靜岡煎茶: '-OcZrPil5KlXI235BzAU',
          玄米茶: '-OcZw4elmQ64tfJ0jYQF'
        },
        { 白茶: '' },
        { 黃茶: '' },
        {
          茗品烏龍茶: '-O_pDjbd9dlW6bgtcWQ8',
          高山烏龍茶包: '-Od875URojJm6L-m8Tr8'
        },
        {
          台茶18號紅玉: '-Od83L_ATEAeJWwmkkAe',
          和紅茶: '-OZsC6vkQYyUnJr11gYH',
          錫蘭紅茶: '-OciTjJTTYWyzde7_Pn3',
          大吉嶺紅茶: '-OcZcsyesrEOYKafv0Iq'
        },
        { 普洱茶: '' },
        { 花茶: '' }
      ]
    }
  },
  props: ['ctaFrom'],
  methods: {
    getAllProducts,
    addToCart
  }
}
</script>

<style>
.cta-box {
  width: calc(100% / 3);
  margin: 10px 5px;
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
