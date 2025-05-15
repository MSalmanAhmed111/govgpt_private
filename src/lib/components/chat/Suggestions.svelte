<script lang="ts">
	import Fuse from 'fuse.js';
	import Bolt from '$lib/components/icons/Bolt.svelte';
	import { getContext, createEventDispatcher } from 'svelte';
	import { settings, WEBUI_NAME } from '$lib/stores';
	import { WEBUI_VERSION } from '$lib/constants';
  
	const i18n = getContext('i18n');
	const dispatch = createEventDispatcher();
  
	export let suggestionPrompts: Array<{ id?: string; content: string; title?: string[] }> = [];
	export let className = '';
	export let inputValue = '';
  
	let sortedPrompts: Array<any> = [];
	let filteredPrompts: Array<any> = [];
	let displayPrompts: Array<any> = [];
  
	const fuseOptions = { keys: ['content', 'title'], threshold: 0.5 };
	let fuse: Fuse<any>;
  
	// Shuffle and prepare Fuse
	$: sortedPrompts = [...suggestionPrompts].sort(() => Math.random() - 0.5);
	$: fuse = new Fuse(sortedPrompts, fuseOptions);
  
	// Filter suggestions
	$: {
	  const text = inputValue.trim();
	  filteredPrompts = text
		? fuse.search(text).map(r => r.item)
		: sortedPrompts;
	  displayPrompts = filteredPrompts.slice(0, 4);
	}
  </script>
  
  <!-- Mobile Header -->
  <div class="block sm:hidden mb-1 flex gap-1 text-xs font-medium items-center text-gray-400 dark:text-gray-600">
	{#if displayPrompts.length > 0}
	  <Bolt />
	  {$i18n.t('Suggested')}
	{:else}
	  <div class="flex w-full {settings?.landingPageMode === 'chat' ? '-mt-1' : 'text-center items-center justify-center'} self-start text-gray-400 dark:text-gray-600">
		{WEBUI_NAME} ‧ v{WEBUI_VERSION}
	  </div>
	{/if}
  </div>
  
  <!-- Desktop Grid -->
  <div class="hidden sm:grid grid-cols-1 w-full sm:grid-cols-2 gap-4 mb-6 {className}">
	{#each displayPrompts as prompt, idx}
	  <button
		class="border border-gray-300 dark:border-gray-600 rounded-xl p-4 text-left hover:bg-gray-50 dark:hover:bg-gray-800 transition {displayPrompts.length === 1 ? 'sm:col-span-2' : ''}"
		on:click={() => dispatch('select', prompt.content)}
	  >
		{#if prompt.title && prompt.title.length >= 2}
		  <div class="font-medium text-base text-gray-900 dark:text-gray-100 mb-1">
			{prompt.title[0]}
		  </div>
		  <div class="text-sm text-base text-gray-500 dark:text-gray-400">
			{prompt.title[1]}
		  </div>
		{:else}
		  <div class="font-semibold text-gray-900 dark:text-gray-100 mb-1">
			{prompt.content}
		  </div>
		  <div class="text-sm text-gray-500 dark:text-gray-400">
			{$i18n.t('Prompt')}
		  </div>
		{/if}
	  </button>
	{/each}
  </div>
  
  <!-- Mobile Waterfall List -->
  <div class="block sm:hidden h-40 overflow-auto scrollbar-none {className} items-start">
	{#each filteredPrompts as prompt, idx (prompt.id || prompt.content)}
	  <button
		class="waterfall flex flex-col flex-1 shrink-0 w-full justify-between px-3 py-2 rounded-xl bg-transparent hover:bg-black/5 dark:hover:bg-white/5 transition group"
		style="animation-delay: {idx * 60}ms"
		on:click={() => dispatch('select', prompt.content)}
	  >
		<div class="flex flex-col text-left">
		  {#if prompt.title && prompt.title[0] !== ''}
			<div class="font-medium text-base dark:text-gray-300 dark:group-hover:text-gray-200 transition line-clamp-1">
			  {prompt.title[0]}
			</div>
			<div class="text-xs text-gray-500 font-normal line-clamp-1">
			  {prompt.title[1]}
			</div>
		  {:else}
			<div class="font-medium dark:text-gray-300 dark:group-hover:text-gray-200 transition line-clamp-1">
			  {prompt.content}
			</div>
			<div class="text-xs text-gray-500 font-normal line-clamp-1">
			  {$i18n.t('Prompt')}
			</div>
		  {/if}
		</div>
	  </button>
	{/each}
  </div>
  
  <style>
	/* Waterfall animation for mobile list */
	@keyframes fadeInUp {
	  0% { opacity: 0; transform: translateY(20px); }
	  100% { opacity: 1; transform: translateY(0); }
	}
	.waterfall {
	  opacity: 0;
	  animation-name: fadeInUp;
	  animation-duration: 200ms;
	  animation-fill-mode: forwards;
	  animation-timing-function: ease;
	}
  
	/* Hide scrollbar */
	.scrollbar-none::-webkit-scrollbar { display: none; }
  </style>
  