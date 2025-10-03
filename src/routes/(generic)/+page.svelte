<script lang="ts">
	import Button from '$lib/components/ui/button/button.svelte';
	import Input from '$lib/components/ui/input/input.svelte';
	import Label from '$lib/components/ui/label/label.svelte';
	import Progress from '$lib/components/ui/progress/progress.svelte';
	import * as Select from '$lib/components/ui/select/index.js';
	import * as Card from '$lib/components/ui/card/index.js';
	import * as Table from '$lib/components/ui/table/index.js';
	import * as Dialog from '$lib/components/ui/dialog/index.js';
    import * as RadioGroup from "$lib/components/ui/radio-group/index.js";
	import FileDropZone from '$lib/components/ui/file-drop-zone/file-drop-zone.svelte';

	const scopes = [
		{ value: 'broad', label: 'Broad range of foods' },
		{ value: 'limited', label: 'Limited range of foods' },
		{ value: 'broadOther', label: 'Broad range of foods + other categories' },
		{ value: 'limitedOther', label: 'Limited range of foods + other categories' },
		{ value: 'other', label: 'Other categories scope only' }
	];

	const forms = [
		{
			form: 'ISO 16140-3',
			type: 'Qualitative',
			method: 'MDA2 Salmonella',
			progress: 30
		},
		{
			form: 'ISO 16140-3',
			type: 'Quantitative',
			method: 'MDA2 Salmonella',
			progress: 10
		},
		{
			form: 'ISO 16140-3',
			type: 'Qualitative',
			method: 'Product 1',
			progress: 30
		}
	];

	let scopeVeri = $state('');
	let scopeVali = $state('');

	const scopeValiContent = $derived(
		scopes.find((f) => f.value === scopeVali)?.label ?? 'Select a scope'
	);
	const scopeVeriContent = $derived(
		scopes.find((f) => f.value === scopeVeri)?.label ?? 'Select a scope'
	);

	const formTypes = [
		{
			id: 1,
			name: 'Qualitative Verification',
			description: 'Qualitative Verification of ISO 16140-3'
		},
		{
			id: 2,
			name: 'Quantitative Verification',
			description: 'Quantitative Verification of ISO 16140-3'
		}
	];
</script>

<section class="mx-10 flex flex-col gap-3 px-4 py-3">
	<div class="mb-10 flex flex-col gap-1">
		<h1 class="mb-3 text-4xl font-black tracking-tight text-green-900">Forms.</h1>
		<h2 class="text-lg font-medium tracking-tight">Your form submissions</h2>
	</div>

	<div>
		<Dialog.Root>
			<Dialog.Trigger>
                <Button class="bg-green-900">Answer new form</Button>
            </Dialog.Trigger>
			<Dialog.Content>
				<Dialog.Header>
					<Dialog.Title>Answer new form for ISO 16140-3</Dialog.Title>
					<Dialog.Description>
                        <div class="flex flex-col gap-4">
                            <h3 class="mb-3">Select the type of form you would like to answer</h3>
                            <RadioGroup.Root value="option-one">
                            <div class="flex items-center space-x-2">
                                <RadioGroup.Item value="option-one" id="option-one" />
                                <Label for="option-one">Qualitative</Label>
                            </div>
                            <div class="flex items-center space-x-2">
                                <RadioGroup.Item value="option-two" id="option-two" />
                                <Label for="option-two">Quantitative</Label>
                            </div>
                            </RadioGroup.Root>
                        </div>
					</Dialog.Description>
				</Dialog.Header>
                <Dialog.Footer>
                    <Button class="bg-green-900" href="/form/qualitative/">Start form</Button>
                </Dialog.Footer>
			</Dialog.Content>
		</Dialog.Root>

        <Dialog.Root>
			<Dialog.Trigger>
                <Button variant="secondary">Import form</Button>
            </Dialog.Trigger>
			<Dialog.Content>
				<Dialog.Header>
					<Dialog.Title>Import form for ISO 16140-3</Dialog.Title>
					<Dialog.Description>
                        <div class="flex flex-col gap-4">
                            <h3 class="mb-3">Import an exported Certifi form</h3>
                            <FileDropZone />
                        </div>
					</Dialog.Description>
				</Dialog.Header>
                <Dialog.Footer>
                    <Button class="bg-green-900">Import</Button>
                </Dialog.Footer>
			</Dialog.Content>
		</Dialog.Root>


	</div>

	<div class="flex gap-3">
		<Table.Root>
			<Table.Header>
				<Table.Row>
					<Table.Head class="w-[100px]">Form</Table.Head>
					<Table.Head>Type</Table.Head>
					<Table.Head>Method to be Verified</Table.Head>
					<Table.Head>Progress</Table.Head>
					<Table.Head>Actions</Table.Head>
				</Table.Row>
			</Table.Header>
			<Table.Body>
				{#each forms as form (form)}
					<Table.Row>
						<Table.Cell class="font-medium">{form.form}</Table.Cell>
						<Table.Cell>{form.type}</Table.Cell>
						<Table.Cell>{form.method}</Table.Cell>
						<Table.Cell><Progress value={form.progress} /></Table.Cell>
						<Table.Cell><Button variant="outline">Options</Button> <Button href="/form/qualitative/" class="bg-green-800">Continue</Button></Table.Cell>
					</Table.Row>
				{/each}
			</Table.Body>
			<Table.Footer></Table.Footer>
		</Table.Root>
		<!-- {#each forms as form (form.id)}
            <Card.Root>
                <Card.Header>
                    <Card.Title>{form.name}</Card.Title>
                    <Card.Description>{form.description}</Card.Description>
                </Card.Header>
                <Card.Content>
                    <Button
                        class="bg-green-900"
                    >Start {form.name}</Button>
                </Card.Content>
                <Card.Footer>
                    <Button variant="secondary">See Responses</Button>
                </Card.Footer>
            </Card.Root>
        {/each} -->
	</div>
</section>
