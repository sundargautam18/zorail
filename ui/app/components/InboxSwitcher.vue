<script setup lang="ts">
import { ref, computed, watch, nextTick } from 'vue'
import { onClickOutside } from '@vueuse/core'
import { ChevronsUpDown, Check, Pin, PinOff, X, ArrowRight, Search } from 'lucide-vue-next'

// Switch between inboxes you've opened before without retyping them. Unlike the
// shared Menu (which closes on any click inside), this popover hosts a filter
// input, per-row pin/remove actions and keyboard navigation.
const z = useZorail()
const { state } = z

const root = ref<HTMLElement | null>(null)
const inputEl = ref<HTMLInputElement | null>(null)
const q = ref('')
const active = ref(0)

const open = computed({
  get: () => state.switcherOpen,
  set: (v: boolean) => { state.switcherOpen = v },
})
onClickOutside(root, () => (open.value = false))

const domain = computed(() => state.config.domain || 'localhost')
function qualify(t: string) {
  t = t.trim().toLowerCase()
  if (!t) return ''
  return t.includes('@') ? t : `${t}@${domain.value}`
}

interface Row { kind: 'saved' | 'open'; inbox: string }
const rows = computed<Row[]>(() => {
  const term = q.value.trim().toLowerCase()
  const saved = z.savedInboxes().filter((i) => !term || i.includes(term))
  const list: Row[] = saved.map((inbox) => ({ kind: 'saved', inbox }))
  const typed = qualify(term)
  if (typed && /^[^\s@]+@[^\s@]+$/.test(typed) && !saved.includes(typed)) {
    list.unshift({ kind: 'open', inbox: typed })
  }
  return list
})

watch(q, () => { active.value = 0 })
watch(open, (v) => {
  if (!v) return
  q.value = ''
  // start on the first inbox that isn't the current one, for quick toggling
  const i = rows.value.findIndex((r) => r.inbox !== state.inbox)
  active.value = i < 0 ? 0 : i
  nextTick(() => inputEl.value?.focus())
})

function go(inbox: string) {
  open.value = false
  if (inbox !== state.inbox) z.openInbox(inbox)
}
function runActive() {
  const r = rows.value[active.value]
  if (r) go(r.inbox)
}
function move(d: number) {
  const n = rows.value.length
  if (n) active.value = (active.value + d + n) % n
}
</script>

<template>
  <div ref="root" class="relative min-w-0">
    <button
      class="group flex min-w-0 max-w-full items-center gap-1.5 rounded-md px-2 py-1 transition-colors hover:bg-accent"
      :class="open ? 'bg-accent' : ''"
      title="Switch inbox (i)"
      @click="open = !open"
    >
      <span class="truncate font-mono text-[13px]">{{ state.inbox }}</span>
      <ChevronsUpDown class="size-3.5 shrink-0 text-muted-foreground transition-colors group-hover:text-foreground" />
    </button>

    <Transition
      enter-active-class="transition duration-150 ease-out"
      enter-from-class="opacity-0 scale-95 -translate-y-1"
      leave-active-class="transition duration-100 ease-in"
      leave-to-class="opacity-0 scale-95 -translate-y-1"
    >
      <div
        v-if="open"
        class="absolute left-0 top-[calc(100%+6px)] z-50 w-[min(380px,85vw)] origin-top-left overflow-hidden rounded-xl border bg-popover shadow-xl shadow-black/20"
        role="dialog" aria-label="Switch inbox"
      >
        <div class="flex h-10 items-center gap-2 border-b px-3">
          <Search class="size-3.5 shrink-0 text-muted-foreground" />
          <input
            ref="inputEl" v-model="q"
            class="h-full flex-1 bg-transparent text-[13px] outline-none placeholder:text-muted-foreground"
            placeholder="Filter, or type a new address…"
            @keydown.down.prevent="move(1)"
            @keydown.up.prevent="move(-1)"
            @keydown.enter.prevent="runActive"
            @keydown.esc.prevent.stop="open = false"
          >
        </div>

        <div class="max-h-[50vh] overflow-y-auto p-1.5">
          <div v-if="!rows.length" class="px-3 py-6 text-center text-[12.5px] text-muted-foreground">
            {{ q.trim() ? 'No saved inbox matches.' : 'Inboxes you open show up here.' }}
          </div>
          <div
            v-for="(r, i) in rows" :key="r.kind + r.inbox"
            class="group/row flex cursor-pointer items-center gap-2 rounded-lg px-2.5 py-1.5 text-[13px]"
            :class="i === active ? 'bg-accent text-foreground' : 'text-muted-foreground'"
            @mouseenter="active = i"
            @click="go(r.inbox)"
          >
            <template v-if="r.kind === 'open'">
              <ArrowRight class="size-3.5 shrink-0" />
              <span class="min-w-0 flex-1 truncate">Open <span class="font-mono text-foreground">{{ r.inbox }}</span></span>
            </template>
            <template v-else>
              <Check v-if="r.inbox === state.inbox" class="size-3.5 shrink-0 text-foreground" />
              <Pin v-else-if="z.isPinned(r.inbox)" class="size-3.5 shrink-0" />
              <span v-else class="size-3.5 shrink-0" />
              <span class="min-w-0 flex-1 truncate font-mono" :class="r.inbox === state.inbox ? 'text-foreground' : ''">{{ r.inbox }}</span>
              <span v-if="z.inboxCount(r.inbox)" class="shrink-0 font-mono text-[11px] tabular-nums text-muted-foreground group-hover/row:hidden">{{ z.inboxCount(r.inbox) }}</span>
              <span class="hidden shrink-0 items-center gap-0.5 group-hover/row:flex">
                <button
                  class="rounded p-1 text-muted-foreground hover:bg-background hover:text-foreground"
                  :title="z.isPinned(r.inbox) ? 'Unpin' : 'Pin to top'"
                  @click.stop="z.togglePin(r.inbox)"
                >
                  <PinOff v-if="z.isPinned(r.inbox)" class="size-3.5" /><Pin v-else class="size-3.5" />
                </button>
                <button
                  class="rounded p-1 text-muted-foreground hover:bg-background hover:text-danger"
                  title="Remove from list"
                  @click.stop="z.removeRecent(r.inbox)"
                ><X class="size-3.5" /></button>
              </span>
            </template>
          </div>
        </div>

        <div class="flex items-center gap-3 border-t px-3 py-1.5 text-[11px] text-muted-foreground">
          <span><kbd>↑↓</kbd> navigate</span><span><kbd>↵</kbd> open</span><span><kbd>esc</kbd> close</span>
        </div>
      </div>
    </Transition>
  </div>
</template>
