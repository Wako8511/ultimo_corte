<script lang="ts">
	export let query: string = '';
	export let onQueryChange: (value: string) => void;
</script>

<label class="search">
	<span>Buscar personaje</span>
	<input
		type="search"
		placeholder="Rick, Morty, Summer..."
		value={query}
		on:input={(event) => onQueryChange((event.currentTarget as HTMLInputElement).value)}
	/>
</label>

<style>
	.search {
		display: grid;
		gap: 0.55rem;
	}

	.search span {
		font-size: 0.92rem;
		color: rgba(237, 247, 255, 0.74);
	}

	input {
		width: 100%;
		box-sizing: border-box;
		border: 1px solid rgba(99, 179, 237, 0.34);
		background: rgba(1, 12, 28, 0.84);
		color: #edf7ff;
		padding: 0.95rem 1rem;
		border-radius: 8px;
		outline: none;
	}

	input::placeholder {
		color: rgba(237, 247, 255, 0.45);
	}

	input:focus {
		border-color: rgba(142, 232, 255, 0.9);
		box-shadow: 0 0 0 4px rgba(0, 188, 212, 0.16);
	}
</style>
