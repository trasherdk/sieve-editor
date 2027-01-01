<script lang="ts">
  export type ScriptTabInfo = {
    id: string
    label: string
    dirty: boolean
    active: boolean
  }

  let {
    tabs,
    onselect,
    onclose,
    onreorder
  }: {
    tabs: ScriptTabInfo[]
    onselect: (id: string) => void
    onclose: (id: string) => void
    onreorder: (fromId: string, toId: string, place: 'before' | 'after') => void
  } = $props()

  let dragId = $state<string | null>(null)
  let dropId = $state<string | null>(null)
  let dropPlace = $state<'before' | 'after'>('before')

  function placeFromEvent(event: DragEvent, el: HTMLElement): 'before' | 'after' {
    const rect = el.getBoundingClientRect()
    return event.clientX < rect.left + rect.width / 2 ? 'before' : 'after'
  }

  function clearDrag(): void {
    dragId = null
    dropId = null
  }
</script>

<div
  class="flex shrink-0 items-end gap-0.5 overflow-x-auto overflow-y-hidden border-b border-line bg-ink px-1.5 pt-1.5"
  role="tablist"
  tabindex="-1"
  ondragover={(event) => {
    if (!dragId) return
    event.preventDefault()
    if (event.dataTransfer) event.dataTransfer.dropEffect = 'move'
  }}
  ondrop={(event) => {
    event.preventDefault()
    const fromId = dragId || event.dataTransfer?.getData('text/plain')
    const last = tabs[tabs.length - 1]
    if (fromId && last && fromId !== last.id) onreorder(fromId, last.id, 'after')
    clearDrag()
  }}
>
  {#each tabs as tab (tab.id)}
    <div
      class="group relative flex max-w-52 shrink-0 items-stretch rounded-t border border-b-0 {tab.active
        ? 'z-10 -mb-px border-line border-t-2 border-t-accent bg-tab-active text-zinc-100'
        : 'border-line/70 border-t-2 border-t-transparent bg-tab text-zinc-400 hover:bg-hover hover:text-zinc-100'} {dragId ===
      tab.id
        ? 'cursor-grabbing opacity-50'
        : 'cursor-grab'} {dropId === tab.id && dropPlace === 'before'
        ? 'shadow-[-2px_0_0_0_var(--color-accent)]'
        : ''} {dropId === tab.id && dropPlace === 'after' ? 'shadow-[2px_0_0_0_var(--color-accent)]' : ''}"
      role="presentation"
      draggable="true"
      ondragstart={(event) => {
        if ((event.target as HTMLElement).closest('[data-close]')) {
          event.preventDefault()
          return
        }
        dragId = tab.id
        event.dataTransfer?.setData('text/plain', tab.id)
        if (event.dataTransfer) event.dataTransfer.effectAllowed = 'move'
      }}
      ondragover={(event) => {
        if (!dragId || dragId === tab.id) return
        event.preventDefault()
        event.stopPropagation()
        dropId = tab.id
        dropPlace = placeFromEvent(event, event.currentTarget as HTMLElement)
        if (event.dataTransfer) event.dataTransfer.dropEffect = 'move'
      }}
      ondragleave={(event) => {
        const next = event.relatedTarget as Node | null
        if (dropId === tab.id && !(event.currentTarget as HTMLElement).contains(next)) dropId = null
      }}
      ondrop={(event) => {
        event.preventDefault()
        event.stopPropagation()
        const fromId = dragId || event.dataTransfer?.getData('text/plain')
        if (fromId && fromId !== tab.id) {
          onreorder(fromId, tab.id, placeFromEvent(event, event.currentTarget as HTMLElement))
        }
        clearDrag()
      }}
      ondragend={clearDrag}
    >
      <button
        type="button"
        role="tab"
        aria-selected={tab.active}
        class="flex min-w-0 flex-1 items-center gap-1.5 px-3 py-1.5 text-left text-xs"
        title={tab.label}
        onclick={() => onselect(tab.id)}
        onauxclick={(e) => {
          if (e.button === 1) {
            e.preventDefault()
            onclose(tab.id)
          }
        }}
      >
        {#if tab.dirty}
          <span class="size-1.5 shrink-0 rounded-full bg-warn" aria-hidden="true"></span>
        {/if}
        <span class="min-w-0 truncate">{tab.label}</span>
      </button>
      <button
        type="button"
        data-close
        draggable="false"
        class="px-1.5 text-zinc-500 hover:text-zinc-100 {tab.active ? '' : 'opacity-0 group-hover:opacity-100'}"
        title="Close"
        aria-label={`Close ${tab.label}`}
        onclick={(e) => {
          e.stopPropagation()
          onclose(tab.id)
        }}
      >
        ×
      </button>
    </div>
  {/each}
</div>
