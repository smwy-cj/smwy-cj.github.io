<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { withBase } from 'vitepress'
import { entriesFor } from '../entries'
import { labels, profile, routes, type Locale } from '../site'
import Carousel from './Carousel.vue'
import Icon from './Icon.vue'

const props = defineProps<{ locale: Locale }>()
const t = computed(() => labels[props.locale])
const links = computed(() => routes[props.locale])
const homeEl = ref<HTMLElement>()
let observer: IntersectionObserver | undefined

onMounted(() => {
  if (!homeEl.value || matchMedia('(prefers-reduced-motion: reduce)').matches || !('IntersectionObserver' in window)) return
  const targets = Array.from(homeEl.value.querySelectorAll<HTMLElement>('[data-reveal]'))
  const pending = targets.filter(el => el.getBoundingClientRect().top > window.innerHeight * 0.92)
  if (!pending.length) return
  observer = new IntersectionObserver((entries) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue
      entry.target.classList.add('is-revealed')
      observer?.unobserve(entry.target)
    }
  }, { rootMargin: '0px 0px -40px 0px', threshold: 0.08 })
  for (const el of pending) {
    el.classList.add('reveal-pending')
    observer.observe(el)
  }
})

onBeforeUnmount(() => {
  observer?.disconnect()
})
</script>

<template>
  <main id="main-content" ref="homeEl" class="shell home-page" tabindex="-1">
    <h1 class="sr-only">{{ t.home }}</h1>
    <section class="overview-hero profile-with-avatar">
      <img class="profile-avatar" :src="withBase(profile.avatar)" :alt="t.avatar" width="80" height="80" />
      <div class="profile-note">
        <p>{{ profile[locale].description }}</p>
        <a class="inline-link" :href="withBase(links.about)">{{ t.more }} <Icon name="diagonal" :size="13" /></a>
      </div>
    </section>
    <Carousel :items="entriesFor(locale, 'article')" :locale="locale" kind="journal" />
    <Carousel :items="entriesFor(locale, 'project')" :locale="locale" kind="projects" data-reveal />
    <div class="home-end" data-reveal><span>{{ t.end }}</span><a class="inline-link" :href="withBase(links.about)">{{ t.about }} <Icon name="diagonal" :size="13" /></a></div>
  </main>
</template>
