<script lang="ts">
	import Button from '$lib/components/ui/button/button.svelte';
	import FileDropZone from '$lib/components/ui/file-drop-zone/file-drop-zone.svelte';
	import Input from '$lib/components/ui/input/input.svelte';
	import Label from '$lib/components/ui/label/label.svelte';
	import Progress from '$lib/components/ui/progress/progress.svelte';
	import * as Select from '$lib/components/ui/select/index.js';
	import * as Table from '$lib/components/ui/table/index.js';

	const enrichmentProtocols = [
  // Raw meat/poultry
  {
    "sampleMatrix": "Raw ground beef",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "10–24 h"
  },
  {
    "sampleMatrix": "Raw ground beef",
    "sampleSize": "325 g",
    "enrichmentBrothVolume": "975 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "10–24 h"
  },
  {
    "sampleMatrix": "Raw ground chicken",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "10–24 h"
  },
  {
    "sampleMatrix": "Raw ground chicken",
    "sampleSize": "325 g",
    "enrichmentBrothVolume": "975 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "10–24 h"
  },
  {
    "sampleMatrix": "Cooked breaded chicken",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "14–24 h"
  },
  {
    "sampleMatrix": "Cooked breaded chicken",
    "sampleSize": "325 g",
    "enrichmentBrothVolume": "2925 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  // Dry and other foods
  {
    "sampleMatrix": "Dry dog food",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Dry dog food",
    "sampleSize": "375 g",
    "enrichmentBrothVolume": "1500 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Black pepper, raw whole shrimp, raw bagged spinach, pasteurized processed American cheese",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  // Carcass/Rinse
  {
    "sampleMatrix": "Chicken carcass rinse",
    "sampleSize": "30 mL",
    "enrichmentBrothVolume": "30 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Chicken carcass sponge",
    "sampleSize": "1 sponge",
    "enrichmentBrothVolume": "50 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "18–24 h"
  },
  // Other foods/Ingredients
  {
    "sampleMatrix": "Instant nonfat dry milk",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "20–24 h"
  },
  {
    "sampleMatrix": "Cocoa powder",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "24–28 h"
  },
  {
    "sampleMatrix": "Pasteurized liquid whole egg",
    "sampleSize": "100 mL",
    "enrichmentBrothVolume": "900 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Spent sprout irrigation water",
    "sampleSize": "375 mL",
    "enrichmentBrothVolume": "3375 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Creamy peanut butter",
    "sampleSize": "25 g",
    "enrichmentBrothVolume": "225 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Creamy peanut butter",
    "sampleSize": "375 g",
    "enrichmentBrothVolume": "3375 mL ISO BPW",
    "enrichmentTemperature": "37 °C",
    "enrichmentTime": "18–24 h"
  },
  // Environmental
  {
    "sampleMatrix": "Sealed concrete",
    "sampleSize": "1 sponge",
    "enrichmentBrothVolume": "225 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Stainless steel",
    "sampleSize": "1 swab",
    "enrichmentBrothVolume": "10 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "18–24 h"
  },
  {
    "sampleMatrix": "Sealed ceramic tile",
    "sampleSize": "1 sponge",
    "enrichmentBrothVolume": "50 mL ISO BPW (prewarmed)",
    "enrichmentTemperature": "41.5 °C",
    "enrichmentTime": "18–24 h"
  }
];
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
		<h1>Check whether our algorithm had detected the correct enrichment protocols from your</h1>

		<Table.Root>
			<Table.Header>
				<Table.Row>
					<Table.Head>Sample Matrix</Table.Head>
					<Table.Head>Sample Size</Table.Head>
					<Table.Head>Enrichment Broth Volums</Table.Head>
					<Table.Head>Enrichment Temperature</Table.Head>
					<Table.Head>Enrichment Time</Table.Head>
				</Table.Row>
			</Table.Header>
			<Table.Body>
				{#each enrichmentProtocols as protocol (protocol)}
					<Table.Row>
						<Table.Cell class="font-medium"><Input value={protocol.sampleMatrix} /></Table.Cell>
						<Table.Cell><Input value={protocol.sampleSize} /></Table.Cell>
						<Table.Cell><Input value={protocol.enrichmentBrothVolume} /></Table.Cell>
						<Table.Cell><Input value={protocol.enrichmentTemperature} /></Table.Cell>
						<Table.Cell><Input value={protocol.enrichmentTime} /></Table.Cell>
					</Table.Row>
				{/each}
			</Table.Body>
			<Table.Footer></Table.Footer>
		</Table.Root>

		<div>
			<Button
				class="bg-green-800">
				Confirm
			</Button>
			<Button
				variant="secondary">
				Discard
			</Button>
		</div>


	</div>

	<div class="flex max-w-2xl items-center gap-4 justify-self-end">
		<Button variant="secondary" href="/form/qualitative/mvstudy">Back</Button>
		<Progress value={46} />
		<Button class="ml-2 bg-green-900" href="/qualitative/mvstudy/results">Next</Button>
	</div>
</section>
