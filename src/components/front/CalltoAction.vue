<template>
  <div class="col-lg-12 col-md-12 col-sm-12 col-12 order-3 order-md-3 p-4 d-flex">
    <div class="card" style="width: 18rem" v-for="(item, i) in productList" :key="i">
      <!-- <img src="..." class="card-img-top" alt="..." /> -->
      <div class="card-body">
        <p class="card-text">
          {{ (i, item.title) }}
        </p>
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
  },
  watch: {
    ctaFrom(newVal, oldVal) {
      console.log(newVal, oldVal)
      if (newVal !== oldVal && oldVal !== '') this.productList = newVal.slice(0, 3)
    }
  }
}
</script>
