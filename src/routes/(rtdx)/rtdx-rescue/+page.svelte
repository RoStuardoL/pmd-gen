<script lang="ts">
	import { RTDX } from '$lib/generators';
	import PasswordImage from '../PasswordImage.svelte';

	const pokemonList = RTDX.data.pokemon.all(true);
	let team = $state('pmd-gen');
	let dungeonIndex = $state(1);
	let reward = $state(3);
	const dungeon = $derived(RTDX.data.dungeons.get(dungeonIndex));
	let nextId = 1;
	let entries = $state([{ id: 0, floor: 1, pokemon: pokemonList[0].index }]);
	let error = $state('');
	let result = $state<{
		team: string;
		dungeon: string;
		reward: string;
		passwords: { floor: number; pokemon: string; password: string }[];
	} | null>(null);

	function addFloor() {
		const usedFloors = new Set(entries.map((entry) => entry.floor));
		const floor = Array.from({ length: dungeon.floors }, (_, index) => index + 1).find((value) => !usedFloors.has(value));
		if (floor !== undefined) entries.push({ id: nextId++, floor, pokemon: pokemonList[0].index });
	}

	function generate(event: SubmitEvent) {
		event.preventDefault();
		error = '';
		result = null;
		try {
			if (new Set(entries.map((entry) => entry.floor)).size !== entries.length) {
				throw new Error('Choose a different floor for each Pokémon.');
			}
			const passwords = entries.map(({ floor, pokemon }) => ({
				floor,
				pokemon: RTDX.data.pokemon.get(pokemon).name,
				password: RTDX.generateRescue({ team, dungeon: dungeonIndex, floor, pokemon, reward }),
			}));
			const rewardNames: Record<number, string> = { 1: 'Regular', 2: 'Special', 3: 'Deluxe' };
			result = { team, dungeon: dungeon.name, reward: rewardNames[reward], passwords };
		} catch (e) {
			error = e instanceof Error ? e.message : String(e);
		}
	}
</script>

<svelte:head>
	<title>PMD Gen | Rescue Team DX Friend Rescue Password Generator</title>
</svelte:head>

<h4>Rescue Team DX Friend Rescue Generator</h4>
<p>Choose a dungeon and assign a Pokémon to each floor. Add more floors to generate a list of passwords.</p>

<form onsubmit={generate}>
	<div class="form-group">
		<label for="batch-team">Team name:</label>
		<input class="form-control" id="batch-team" type="text" maxlength="12" bind:value={team} required />
	</div>
	<div class="form-group">
		<label for="batch-dungeon">Dungeon:</label>
		<select class="form-control" id="batch-dungeon" bind:value={dungeonIndex} required>
			{#each RTDX.data.dungeons.all(true) as option}
				<option value={option.index}>{option.name}</option>
			{/each}
		</select>
	</div>
	{#each entries as entry, index (entry.id)}
		<fieldset class="border rounded p-3 mb-3">
			<legend class="h6">Request {index + 1}</legend>
			<div class="form-group">
				<label for="batch-floor-{entry.id}">Floor:</label>
				<input class="form-control" id="batch-floor-{entry.id}" type="number" min="1" max={dungeon.floors} step="1" bind:value={entry.floor} required />
				<small class="form-text text-muted">Available floors: 1–{dungeon.floors}</small>
			</div>
			<div class="form-group">
				<label for="batch-pokemon-{entry.id}">Pokémon:</label>
				<select class="form-control" id="batch-pokemon-{entry.id}" bind:value={entry.pokemon} required>
					{#each pokemonList as pokemon}
						<option value={pokemon.index}>{pokemon.name}</option>
					{/each}
				</select>
			</div>
			{#if entries.length > 1}
				<button type="button" class="btn btn-outline-secondary" onclick={() => (entries = entries.filter((item) => item.id !== entry.id))}>Remove floor</button>
			{/if}
		</fieldset>
	{/each}
	<div class="form-group">
		<label for="reward">Reward:</label>
		<select class="form-control" id="reward" bind:value={reward}>
			<option value={3}>Deluxe</option>
			<option value={2}>Special</option>
			<option value={1}>Regular</option>
		</select>
	</div>
	<button type="button" class="btn btn-secondary" onclick={addFloor} disabled={entries.length >= dungeon.floors}>Add floor</button>
	<button type="submit" class="btn btn-primary">Generate</button>
</form>

{#if error}
	<p class="text-danger mt-3" role="alert">{error}</p>
{/if}

{#if result}
	<section class="mt-4">
		<h5>Rescue Request Passwords</h5>
		<p>Team: {result.team} · Dungeon: {result.dungeon} · Reward: {result.reward}</p>
		{#each result.passwords as item}
			<div class="mb-4">
				<h6>Floor {item.floor} — {item.pokemon}</h6>
				<PasswordImage password={item.password} type="rescue" />
				<code class="password-text">{item.password}</code>
			</div>
		{/each}
	</section>
{/if}

<style>
	.password-text {
		overflow-wrap: anywhere;
	}
</style>
