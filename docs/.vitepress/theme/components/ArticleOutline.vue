<script setup lang="ts">
import { nextTick, onMounted, onUnmounted, ref, watch } from 'vue'
import { useData } from 'vitepress'
import { labels } from '../site'
import OutlineBranch, { type OutlineHeading } from './OutlineBranch.vue'
const props = defineProps<{ headings: OutlineHeading[]; pageKey: string }>()
const { lang } = useData()
const expanded = ref(new Set<string>())
const active = ref('')
const navEl = ref<HTMLElement>()
const tocIndicator = ref<{ top: number; height: number }>()
let tocObserver: ResizeObserver | undefined
let frame = 0
let mounted = false
function alignTocIndicator() {
  const nav = navEl.value
  if (!nav) return
  const current = nav.querySelector<HTMLElement>('a[aria-current]')
  if (!current) {
    tocIndicator.value = undefined
    return
  }
  const navRect = nav.getBoundingClientRect()
  const rect = current.getBoundingClientRect()
  if (!rect.height) {
    tocIndicator.value = undefined
    return
  }
  tocIndicator.value = { top: rect.top - navRect.top, height: rect.height }
}
function expand(slug: string) { expanded.value.add(slug) }
function toggle(slug: string) {
  if (expanded.value.has(slug)) expanded.value.delete(slug)
  else expand(slug)
}
function select(slug: string) {
  active.value = slug
  expand(slug)
}
function flatten(headings: OutlineHeading[]): OutlineHeading[] {
  return headings.flatMap(heading => [heading, ...flatten(heading.children)])
}
function revealHash() {
  let slug: string
  try { slug = decodeURIComponent(location.hash.slice(1)) } catch { return }
  function reveal(headings: OutlineHeading[]): boolean {
    for (const heading of headings) {
      if (heading.slug === slug) { expand(heading.slug); return true }
      if (reveal(heading.children)) { expand(heading.slug); return true }
    }
    return false
  }
  if (reveal(props.headings)) active.value = slug
}
function updateActive() {
  frame = 0
  const headings = flatten(props.headings)
  let slug = headings[0]?.slug || ''
  for (const heading of headings) {
    const element = document.getElementById(heading.slug)
    if (element && element.getBoundingClientRect().top <= 130) slug = heading.slug
  }
  active.value = slug
}
function onScroll() { if (!frame) frame = requestAnimationFrame(updateActive) }
watch(() => props.pageKey, async () => {
  expanded.value = new Set()
  active.value = ''
  await nextTick()
  if (mounted) { updateActive(); revealHash(); alignTocIndicator() }
})
watch([active, () => expanded.value.size], alignTocIndicator, { flush: 'post' })
onMounted(() => {
  mounted = true
  updateActive()
  revealHash()
  alignTocIndicator()
  if (navEl.value) {
    tocObserver = new ResizeObserver(alignTocIndicator)
    tocObserver.observe(navEl.value)
  }
  window.addEventListener('hashchange', revealHash)
  window.addEventListener('scroll', onScroll, { passive: true })
})
onUnmounted(() => {
  mounted = false
  tocObserver?.disconnect()
  cancelAnimationFrame(frame)
  window.removeEventListener('hashchange', revealHash)
  window.removeEventListener('scroll', onScroll)
})
</script>

<template>
  <nav ref="navEl" class="article-outline" :class="{ 'has-indicator': !!tocIndicator }"
    :aria-label="labels[lang === 'en' ? 'en' : 'zh'].toc" @transitionend="alignTocIndicator">
    <span v-if="tocIndicator" class="toc-indicator" aria-hidden="true"
      :style="{ transform: `translateY(${tocIndicator.top}px)`, height: `${tocIndicator.height}px` }"></span>
    <OutlineBranch :headings="headings" :expanded="expanded" :active="active" :english="lang === 'en'" @toggle="toggle" @select="select" />
  </nav>
</template>
