Welcome to the jquery.cascade wiki!

A jQuery plugin for three-tiers cascade select.  
一个用于三层级联选择的jQuery插件。

```
# jquery.cascade


##Introduction


##Features
Small, only weighs 2kb
Insanely easy to use, it's just a component with a couple props
Small and focus, only 580 bytes and exports a single function.
Supporting all modern browsers and IE9+.
- Light-weight, 1KB and that's all!

##Install
$ npm install --save vue-mugen-scroll
CDN: https://unpkg.com/vue-mugen-scroll/dist/
Demo: 

##Usage
<template>
  <div id="app">
    <div class="list">your list of items</div>
    <!-- add the component right after your list -->
    <mugen-scroll :handler="fetchData" :should-handle="!loading">
      loading...
    </mugen-scroll>
  </div>
</template>

<script>
  import MugenScroll from 'vue-mugen-scroll'
  export default {
    data() {
      // do not run handler when it's loading
      return {loading: false}
    },
    methods: {
      fetchData() {
        this.loading = true
        // ... the code you wanna run to fetch data
        this.loading = false
      }
    },
    components: {MugenScroll}
  }
</script>


##API

```