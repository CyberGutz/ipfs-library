<!-- CapaLivro.svelte -->
<script>
	let { book } = $props();

	const fontes = $derived(
		[
            book.capaFallback2,
			book.capa,
			book.capaFallback && `${book.capaFallback}.png`,
			book.capaFallback && `${book.capaFallback}.jpg`,
		].filter(Boolean),
	);

	const TIMEOUT_MS = 4000;
	let i = $state(0);
	let carregou = false;

	function proxima() {
		if (i < fontes.length - 1) i++;
	}

	$effect(() => {
		const atual = i; // reinicia o timer a cada troca de fonte
		carregou = false;
		const t = setTimeout(() => {
			if (!carregou && atual === i) proxima();
		}, TIMEOUT_MS);
		return () => clearTimeout(t);
	});
</script>

<img
	class="size-full object-cover"
	src={fontes[i]}
	alt="Capa de {book.titulo}"
	referrerpolicy="no-referrer"
	onload={() => (carregou = true)}
	onerror={proxima}
/>