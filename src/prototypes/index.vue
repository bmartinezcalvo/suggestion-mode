<script setup lang="ts">
definePage({
  meta: {
    platform: 'web',
  },
})

import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

import ArticleLive from '@/components/article/ArticleLive.vue'
import ChromeWrapper from '@/components/chrome/ChromeWrapper.vue'
import ChristmasLights from './christmas-lights/ChristmasLights.vue'

const editing = ref(false)
const article = computed(() => 'Christmas')

/** Lights on whenever the Visual Editor's suggestions toggle (lightbulb) is on. */
const lightsOn = ref(false)
let observer: MutationObserver | null = null

onMounted(() => {
  const check = () => {
    lightsOn.value = !!document.querySelector('.ve-editor--suggestions')
  }
  observer = new MutationObserver(check)
  observer.observe(document.body, { subtree: true, childList: true, attributes: true, attributeFilter: ['class'] })
  check()
})
onBeforeUnmount(() => observer?.disconnect())

/**
 * Song: the official video (BrendaLeeVEVO) embedded from YouTube, not a copy of the recording.
 * Change SONG_START to the second where the chorus starts.
 */
const SONG_ID = 'TFsZy9t-qDc'
const SONG_START = 0
const songSrc = `https://www.youtube-nocookie.com/embed/${SONG_ID}?autoplay=1&start=${SONG_START}&loop=1&playlist=${SONG_ID}&controls=0&modestbranding=1&rel=0`
</script>

<template>
  <ChromeWrapper>
    <ArticleLive v-model:editing="editing" editable :article="article" />
  </ChromeWrapper>
  <Teleport to="body">
    <template v-if="editing && lightsOn">
      <ChristmasLights />
      <iframe
        class="xmas-song"
        :src="songSrc"
        title="Brenda Lee - Rockin' Around the Christmas Tree"
        allow="autoplay; encrypted-media"
      />
    </template>
  </Teleport>
</template>

<style scoped>
/* Small player in the corner, above the night overlay. */
.xmas-song {
  position: fixed;
  left: 16px;
  bottom: 16px;
  z-index: 1001;
  width: 200px;
  height: 113px;
  border: 0;
  border-radius: 8px;
  box-shadow: 0 0 16px 4px rgba(255, 210, 63, 0.6);
}
</style>
