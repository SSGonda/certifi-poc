<script lang="ts">
	import Button from '$lib/components/ui/button/button.svelte';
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
			Scope of Verification
		</h2>
	</div>

	<div class="mb-10 flex flex-col gap-4">
		<div class="flex w-full max-w-sm flex-col gap-1.5">
			<Label for="method">Method to be verified</Label>
			<Input type="method" placeholder="Name of your method" />
		</div>

		<div class="mt-4 flex w-full max-w-sm flex-col gap-1.5">
			<Label for="scopeVali">Scope of Validation for the Method</Label>
			<Select.Root type="single" name="scopeVali" bind:value={scopeVali}>
				<Select.Trigger class="w-full">
					{scopeValiContent}
				</Select.Trigger>
				<Select.Content>
					<Select.Group>
						<Select.Label>Scopes</Select.Label>
						{#each scopes as scope (scope.value)}
							<Select.Item value={scope.value} label={scope.label}>
								{scope.label}
							</Select.Item>
						{/each}
					</Select.Group>
				</Select.Content>
			</Select.Root>
		</div>

		<div class="mt-4 flex w-full max-w-sm flex-col gap-1.5">
			<Label for="scopeVeri">Scope of Verification for the Method</Label>
			<Select.Root type="single" name="scopeVeri" bind:value={scopeVeri}>
				<Select.Trigger class="w-full">
					{scopeVeriContent}
				</Select.Trigger>
				<Select.Content>
					<Select.Group>
						<Select.Label>Scopes</Select.Label>
						{#each scopes as scope (scope.value)}
							<Select.Item value={scope.value} label={scope.label}>
								{scope.label}
							</Select.Item>
						{/each}
					</Select.Group>
				</Select.Content>
			</Select.Root>
		</div>
	</div>

	<div class="flex max-w-2xl items-center gap-4 justify-self-end">
		<Button variant="secondary" href="/">Back</Button>
		<Progress value={30} />
		<Button class="ml-2 bg-green-900" href="/form/qualitative/mvstudy">Next</Button>
	</div>
</section>
