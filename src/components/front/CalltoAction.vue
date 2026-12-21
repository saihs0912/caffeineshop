<template>
  <div class="card" style="width: 18rem">
    <!-- <img src="..." class="card-img-top" alt="..." /> -->
    <div class="card-body">
      <p class="card-text">
        Some quick example text to build on the card title and make up the bulk of the card's
        content.
      </p>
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
      goToProduct: [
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
          哥倫比亞咖啡豆: '-OcjFqGeboXrIydvhP2f'
        },
        {
          巴西咖啡豆: '-OcixgEpXHW3h-bwVCyz',
          濾掛式巴西咖啡: '-Od9fUDe8SjweNJG_hWh'
        },
        {
          美式綜合咖啡豆: '-O_R5KeJCVDR2US5cAnM'
        }
      ]
    }
  },
  methods: {
    getAllProducts,
    addToCart
  },
  async created() {
    try {
      const products = await getAllProducts(this.$http)
      this.productList = products
      console.log(this.productList)
    } catch (err) {
      this.$InformMessage(err, err.message)
    }
  }
}
</script>
