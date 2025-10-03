<script lang="ts" module>
	import BookOpenIcon from '@lucide/svelte/icons/book-open';
	import BotIcon from '@lucide/svelte/icons/bot';
	import GalleryVerticalEndIcon from '@lucide/svelte/icons/gallery-vertical-end';
	import BookA from '@lucide/svelte/icons/book-a';
	// This is sample data.
	const data = {
		user: {
			name: 'Food Company 1',
			email: 'food@company.com',
			avatar: '/avatars/shadcn.jpg'
		},
		teams: [
			{
				name: 'Foodtastic Form',
				logo: GalleryVerticalEndIcon,
				plan: 'Enterprise'
			}
		],
		navMain: [
			{
				title: 'Qualitative',
				url: '#',
				icon: BookOpenIcon,
				isActive: true,
				items: [
					{
						title: 'Scope of Verification',
						url: '/form/qualitative'
					},
                    {
						title: 'Method Validation Study',
						url: '/form/qualitative/mvstudy'
					},
					{
						title: 'Implementation Verification',
						url: '#'
					},
					{
						title: 'Food Item Verification',
						url: '#'
					},
					{
						title: 'Protocol to Verification',
						url: '#'
					}
				]
			},
			{
				title: 'Quantitative',
				url: '#',
				icon: BotIcon,
				items: [
					{
						title: 'TODO',
						url: '#'
					}
				]
			}
		],
		projects: [
			{
				name: 'MDA2 Salmonella',
				url: '#',
				icon: BookA
			},
			{
				name: 'Submission 2',
				url: '#',
				icon: BookA
			},
			{
				name: 'Submission 3',
				url: '#',
				icon: BookA
			}
		]
	};
</script>

<script lang="ts">
	import NavMain from './nav-main.svelte';
	import NavProjects from './nav-projects.svelte';
	import NavUser from './nav-user.svelte';
	import * as Sidebar from '$lib/components/ui/sidebar/index.js';
	import type { ComponentProps } from 'svelte';

	let {
		ref = $bindable(null),
		collapsible = 'icon',
		...restProps
	}: ComponentProps<typeof Sidebar.Root> = $props();
</script>

<Sidebar.Root {collapsible} {...restProps}>
	<Sidebar.Header>
		<!-- <TeamSwitcher teams={data.teams} /> -->
		<a href="/">
			<h1 class="px-2 pt-4 text-xl font-black text-green-800">Certifi</h1>
		</a>
	</Sidebar.Header>
	<Sidebar.Content>
		<NavMain items={data.navMain} />
		<NavProjects projects={data.projects} title="Submissions" />
	</Sidebar.Content>
	<Sidebar.Footer>
		<NavUser user={data.user} />
	</Sidebar.Footer>
	<Sidebar.Rail />
</Sidebar.Root>
