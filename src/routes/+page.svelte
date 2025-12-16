<script lang="ts">
	import { Badge } from '$lib/components/ui/badge';
	import { Button } from '$lib/components/ui/button';
	import { Input } from '$lib/components/ui/input';

	interface Message {
		type: 'send' | 'recv';
		content: string;
	}

	let message = $state('');

	let sentMessages = $state<Message[]>([]);
	let messages = $state<Message[]>([]);

	let url = $state('wss://echo.websocket.org');
	let socket = $state<WebSocket>();

	let historyIndex = $state<number | null>(null);

	function sendMessage(ev: Event) {
		ev.preventDefault();

		if (!ev.target || !(ev.target instanceof HTMLFormElement) || !socket) return;

		socket.send(message);
		sentMessages.push({ type: 'send', content: message });
		messages.push({ type: 'send', content: message });

		message = '';
		historyIndex = null;
	}
</script>

<div class="flex h-screen w-screen flex-col">
	<nav
		class="flex w-screen items-center gap-2 border-b border-sidebar-border bg-sidebar p-2 font-mono"
	>
		<Input placeholder="wss://echo.websocket.org" bind:value={url} />
		<Button
			onclick={() => {
				if (socket === undefined) {
					socket = new WebSocket(url);
					socket.onmessage = (e: MessageEvent) => {
						if (typeof e.data === 'string') messages.push({ type: 'recv', content: e.data });
						else if (e.data instanceof Blob) {
							messages.push({ type: 'recv', content: `[Binary] ${e.data.size} bytes` });
						}
					};
					socket.onclose = () => {
						socket = undefined;
					};
				} else {
					socket.close();
				}
			}}
		>
			{#if socket === undefined}
				Connect
			{:else if socket}
				Disconnect
			{/if}
		</Button>
	</nav>

	<main class="m-2 flex grow flex-col gap-2 overflow-auto">
		{#each messages as message (message)}
			<div
				class="flex w-fit flex-col gap-2 rounded-(--radius-md) {message.type === 'send'
					? 'bg-primary text-primary-foreground'
					: 'bg-secondary text-secondary-foreground'} p-2 font-mono"
			>
				<Badge variant="secondary" class={message.type === 'recv' ? 'bg-primary' : ''}
					>{message.type.toUpperCase()}</Badge
				>
				<span class="text-sm">{message.content}</span>
			</div>
		{/each}
	</main>

	<nav class="border-t border-sidebar-border bg-sidebar p-2 font-mono">
		<form class="flex items-center gap-2" onsubmit={sendMessage}>
			<Input
				bind:value={message}
				placeholder="Message"
				defaultValue=""
				id="message"
				name="message"
				onkeydown={(e) => {
					if (sentMessages.length === 0) return;

					if (e.key === 'ArrowUp') {
						e.preventDefault();

						if (historyIndex === null) {
							historyIndex = sentMessages.length - 1;
						} else if (historyIndex > 0) {
							historyIndex--;
						}

						message = sentMessages[historyIndex].content;
					}

					if (e.key === 'ArrowDown') {
						e.preventDefault();

						if (historyIndex === null) return;

						if (historyIndex < sentMessages.length - 1) {
							historyIndex++;
							message = sentMessages[historyIndex].content;
						} else {
							historyIndex = null;
							message = '';
						}
					}
				}}
			/>
			<Button disabled={socket === undefined} type="submit">Send</Button>
		</form>
	</nav>
</div>
