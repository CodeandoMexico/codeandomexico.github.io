<script>
	import { browser } from '$app/environment';
	import { updateMenuSelector } from '@/lib/menuSelectorUpdater.js';
	import ReadingTime from '@/components/ReadingTime.svelte';
	import HumanDate from '@/components/HumanDate.svelte';
	import CmsImage from '@/components/CmsImage.svelte';
	let { data } = $props();
	const post = $derived(data.post);
	const date = $derived(post.date_published || post.date_created);
	/** @type {string[]} */
	const authorNames = $derived(
		(post.authors ?? []).flatMap(
			(/** @type {{ authors_id?: { name?: string } | null }} */ author) =>
				author.authors_id?.name ? [author.authors_id.name] : []
		)
	);
	let title = '';

	$effect(() => {
		const cleanup = updateMenuSelector({ url: '/blog', color: 'text-cmxgreen' });
		if (browser) {
			title = document.title;
		}
		return () => {
			cleanup();
			if (browser) {
				document.title = title;
			}
		};
	});
</script>

<svelte:head>
	<title>{post.title}</title>
	<meta name="description" content={post.meta_description} />
	<meta property="og:title" content={post.title} />
	<meta property="og:description" content={post.meta_description} />
	<meta
		property="og:image"
		content={`https://content.codeandomexico.org/assets/${post.post_image}`}
	/>
</svelte:head>

<article class="my-10 pt-hero" itemscope itemtype="https://schema.org/BlogPosting">
	<div class="container m-auto max-w-prose mb-8 px-4">
		<h1 itemprop="headline" class="text-5xl font-black mb-4">{post.title}</h1>
		{#if authorNames.length}
			<p class="text-xl my-4">
				Por
				{#each authorNames as name, i}
					<span itemprop="author" itemscope itemtype="https://schema.org/Person">
						<span itemprop="name">{name}</span>
					</span>{#if i < authorNames.length - 1}, {/if}
				{/each}
			</p>
		{/if}
		{#if date}
			<p class="text-lg text-gray-500">
				<time itemprop={post.date_published ? 'datePublished' : 'dateCreated'} datetime={date}>
					<HumanDate {date} />
				</time>
			</p>
		{/if}
		<p class="text-sm text-gray-500">
			<ReadingTime text={post.content} />
		</p>
	</div>
	{#if post.post_image}
		<CmsImage
			itemprop="image"
			assetId={post.post_image}
			alt=""
			class="w-full max-h-[450px] object-cover mb-8"
		/>
	{/if}
	<div
		class="container m-auto px-4 prose prose-blockquote:text-2xl prose-blockquote:border-green-400"
	>
		<div itemprop="articleBody" class="prose text-lg">{@html post.content}</div>
	</div>
</article>
