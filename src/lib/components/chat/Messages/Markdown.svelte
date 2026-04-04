<script>
	import { onDestroy } from 'svelte';
	import { marked } from 'marked';
	import { replaceTokens, processResponseContent } from '$lib/utils';
	import { user } from '$lib/stores';

	import markedExtension from '$lib/utils/marked/extension';
	import markedKatexExtension from '$lib/utils/marked/katex-extension';
	import { disableSingleTilde } from '$lib/utils/marked/strikethrough-extension';
	import { mentionExtension } from '$lib/utils/marked/mention-extension';
	import colonFenceExtension from '$lib/utils/marked/colon-fence-extension';

	import MarkdownTokens from './Markdown/MarkdownTokens.svelte';
	import footnoteExtension from '$lib/utils/marked/footnote-extension';
	import citationExtension from '$lib/utils/marked/citation-extension';

	export let id = '';
	export let content;
	export let done = true;
	export let model = null;
	export let save = false;
	export let preview = false;

	export let paragraphTag = 'p';
	export let editCodeBlock = true;
	export let topPadding = false;

	export let sourceIds = [];
	export let outputItems = [];

	export let onSave = () => {};
	export let onUpdate = () => {};

	export let onPreview = () => {};

	export let onSourceClick = () => {};
	export let onTaskClick = () => {};

	let tokens = [];
	let pendingUpdate = null;
	let pendingTimeout = null;
	let lastContent = '';
	let lastParsedContent = '';
	let parseVersion = 0;

	const options = {
		throwOnError: false,
		breaks: true
	};

	marked.use(markedKatexExtension(options));
	marked.use(markedExtension(options));
	marked.use(citationExtension(options));
	marked.use(footnoteExtension(options));
	marked.use(colonFenceExtension(options));
	marked.use(disableSingleTilde);
	marked.use({
		extensions: [
			mentionExtension({ triggerChar: '@' }),
			mentionExtension({ triggerChar: '#' }),
			mentionExtension({ triggerChar: '$' })
		]
	});

	const parseTokens = () => {
		if (content === lastContent) return;
		lastContent = content;

		const processed = replaceTokens(processResponseContent(content), model?.name, $user?.name);
		if (processed === lastParsedContent) return;
		lastParsedContent = processed;

		tokens = marked.lexer(processed);
	};

	const getStreamingParseDelay = (length) => {
		if (length >= 120000) return 140;
		if (length >= 80000) return 110;
		if (length >= 50000) return 90;
		if (length >= 25000) return 70;
		return 50;
	};

	const clearPendingParsers = () => {
		cancelAnimationFrame(pendingUpdate);
		pendingUpdate = null;
		if (pendingTimeout) {
			clearTimeout(pendingTimeout);
			pendingTimeout = null;
		}
	};

	const scheduleStreamingParse = (delayMs) => {
		if (pendingUpdate || pendingTimeout) return;
		pendingTimeout = setTimeout(() => {
			pendingTimeout = null;
			pendingUpdate = requestAnimationFrame(() => {
				pendingUpdate = null;
				parseTokens();
			});
		}, delayMs);
	};

	const updateHandler = (content) => {
		if (content === null || content === undefined) return;
		const version = ++parseVersion;

		if (done) {
			clearPendingParsers();
			queueMicrotask(() => {
				if (version === parseVersion) {
					parseTokens();
				}
			});
			return;
		}

		scheduleStreamingParse(getStreamingParseDelay(content.length));
	};

	$: updateHandler(content);

	// Throttle parsing to once per animation frame while streaming
	$: onDestroy(() => {
		clearPendingParsers();
	});
</script>

{#key id}
	<MarkdownTokens
		{tokens}
		{id}
		{done}
		{save}
		{preview}
		{paragraphTag}
		{editCodeBlock}
		{sourceIds}
		{outputItems}
		{topPadding}
		{onTaskClick}
		{onSourceClick}
		{onSave}
		{onUpdate}
		{onPreview}
	/>
{/key}
