<script lang="ts" module>
	import BookOpenIcon from '@lucide/svelte/icons/book-open';
	import BotIcon from '@lucide/svelte/icons/bot';
	import GalleryVerticalEndIcon from '@lucide/svelte/icons/gallery-vertical-end';
	import BookA from '@lucide/svelte/icons/book-a';
    import Home from '@lucide/svelte/icons/home';
    import Settings from '@lucide/svelte/icons/settings';
	// This is sample data.
	const data = {
		user: {
			name: 'Food Company 1',
			email: 'food@company.com',
			avatar: '/avatars/shadcn.jpg'
		},
		projects: [
			{
				name: 'Forms',
				url: '#',
				icon: BookA
			},
			{
				name: 'Settings',
				url: '#',
				icon: Settings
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
		<h1 class="px-2 pt-4 text-xl font-black text-green-800">Certifi</h1>
	</Sidebar.Header>
	<Sidebar.Content>
		<!-- <NavMain items={data.navMain} /> -->
		<NavProjects projects={data.projects} title="Navigation" />
	</Sidebar.Content>
	<Sidebar.Footer>
		<NavUser user={data.user} />
	</Sidebar.Footer>
	<Sidebar.Rail />
</Sidebar.Root>
