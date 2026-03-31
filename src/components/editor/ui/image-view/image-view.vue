<script setup lang="ts">
import type { ImageAttrs } from 'prosekit/extensions/image'
import type { VueNodeViewProps } from 'prosekit/vue'
import { computed, onMounted, onUnmounted } from 'vue'


const URLS = Array.from({ length: 100 }, (_, i) => `https://static.photos/yellow/640x360/${i + 1}`)

const props = defineProps<VueNodeViewProps>()

const attrs = computed(() => props.node.value.attrs as ImageAttrs)
const url = computed(() => attrs.value.src || '')

onMounted(() => {
  console.warn("mounted");

  const randomMs = Math.floor(Math.random() * 5_000) + 1_000;

  const id = setInterval(() => {
    const newURL = URLS[Math.floor(Math.random() * URLS.length)];
    console.log(`update image from ${url.value} to ${newURL} after ${randomMs}ms`);
    props.setAttrs({ src: newURL });
  }, randomMs);

  onUnmounted(() => {
    clearInterval(id);
    console.warn("unmounted");
  })
});



</script>

<template>
    <img
      :src="url"
      alt="upload preview"
      :data-selected="props.selected.value ? 'true' : undefined"
      class="h-full w-full max-w-full max-h-full object-contain data-selected:outline-4 data-selected:outline-blue-500 data-selected:outline-offset-2"
    />
</template>
