<script lang="ts">
	import Button from '$lib/components/ui/button/button.svelte';
	import FileDropZone from '$lib/components/ui/file-drop-zone/file-drop-zone.svelte';
	import Input from '$lib/components/ui/input/input.svelte';
	import Label from '$lib/components/ui/label/label.svelte';
	import Progress from '$lib/components/ui/progress/progress.svelte';
	import * as Select from '$lib/components/ui/select/index.js';

	const scopes = [
		{ value: 'broad', label: 'Broad range of foods' },
		{ value: 'limited', label: 'Limited range of foods' },
		{ value: 'broadOther', label: 'Broad range of foods + other categories' },
		{ value: 'limitedOther', label: 'Limited range of foods + other categories' },
		{ value: 'other', label: 'Other categories scope only' }
	];

	let scopeVeri = $state('');
	let scopeVali = $state('');

	const scopeValiContent = $derived(
		scopes.find((f) => f.value === scopeVali)?.label ?? 'Select a scope'
	);
	const scopeVeriContent = $derived(
		scopes.find((f) => f.value === scopeVeri)?.label ?? 'Select a scope'
	);
</script>

<section class="mx-10 my-10 flex flex-col gap-3 px-4 py-3">
	<div class="mb-10 flex flex-col gap-1">
		<h1 class="mb-3 text-4xl font-black tracking-tight text-green-900">
			Qualitative Verification.
		</h1>
		<h2 class="text-lg font-medium tracking-tight">
			Method Validation Study
		</h2>
	</div>

	<div class="mb-10 flex flex-col gap-4">
		<div class="flex w-full max-w-sm flex-col gap-4">
			<Label for="method">Input your Validation Study (pdf)</Label>
			<FileDropZone />
		</div>
	</div>

	<div class="flex max-w-2xl items-center gap-4 justify-self-end">
		<Button variant="secondary" href="/form/qualitative">Back</Button>
		<Progress value={46} />
		<Button class="ml-2 bg-green-900" href="/form/qualitative/mvstudy/llmanalysis">Next</Button>
	</div>
</section>
