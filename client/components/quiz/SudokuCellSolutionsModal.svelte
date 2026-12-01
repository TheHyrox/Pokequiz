<script lang="ts">
    /**
     * @brief Modal showing every Pokémon that could fit in an empty/error Sudoku cell after a loss
     * @description Displays the cell's row & column restrictions, total valid candidate count,
     *              a search filter, and a scrollable grid of all valid Pokémon for that cell.
     */
    import { onMount, createEventDispatcher } from 'svelte';
    import TextInput from '../TextInput.svelte';
    import type { PokemonOption } from '../Autocomplete.svelte';
    import { getLabel, type LabelKey } from '../../src/lib/translations';
    import { getSpriteUrl } from '../../../shared/constants/sprites';
    import { normalizeText } from '../../../shared/utils/textUtils';
    import type { SudokuRestriction } from '../../../shared/types';

    /** Row index (0-based) */
    export let rowIndex: number;
    /** Column index (0-based) */
    export let colIndex: number;
    /** Restriction for the selected cell's row */
    export let rowRestriction: SudokuRestriction;
    /** Restriction for the selected cell's column */
    export let colRestriction: SudokuRestriction;
    /** All valid Pokémon matching both row & column restrictions for this cell */
    export let validPokemonList: PokemonOption[] = [];
    /** Set of already used Pokémon IDs across the grid */
    export let usedPokemonIds: Set<number> = new Set();
    /** Whether single answers only is enabled */
    export let uniquePokemonOnly: boolean = true;
    /** Current language code */
    export let languageCode: string = 'en';

    const dispatch = createEventDispatcher<{
        inspectPokemon: { id: number; name: string };
        close: void;
    }>();

    let searchQuery: string = '';
    let searchInputRef: TextInput;

    function l(key: LabelKey): string {
        return getLabel(languageCode, key);
    }

    function getRestrictionLabel(r: SudokuRestriction): string {
        return getLabel(languageCode, r.labelKey as LabelKey);
    }

    function getCategoryLabel(r: SudokuRestriction): string {
        return getLabel(languageCode, `sudoku_cat_${r.category}` as LabelKey);
    }

    function handleClose(): void {
        dispatch('close');
    }

    $: filteredResults = (() => {
        const term = normalizeText(searchQuery.trim());
        if (!term) return validPokemonList;
        return validPokemonList.filter(
            p => normalizeText(p.name).includes(term) || String(p.id) === term
        );
    })();

    onMount(() => {
        setTimeout(() => {
            searchInputRef?.focus();
        }, 50);

        const handleKeyDown = (e: KeyboardEvent) => {
            if (e.key === 'Escape') {
                e.stopPropagation();
                handleClose();
            }
        };
        window.addEventListener('keydown', handleKeyDown);
        return () => window.removeEventListener('keydown', handleKeyDown);
    });
</script>

<div
    class="sudoku-solutions-overlay fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4 z-50"
    on:click|self={handleClose}
    on:keydown={(e) => e.key === 'Escape' && handleClose()}
    role="dialog"
    aria-modal="true"
    aria-label={l('sudoku_possiblePokemonForCell')
        .replace('{0}', String(rowIndex + 1))
        .replace('{1}', String(colIndex + 1))}
    tabindex="-1"
>
    <div class="sudoku-solutions-modal bg-white dark:bg-gray-800 rounded-2xl shadow-2xl max-w-2xl w-full p-6 border border-gray-200 dark:border-gray-700 flex flex-col max-h-[88vh]">
        <!-- Header -->
        <div class="flex items-center justify-between gap-3 mb-4">
            <div class="flex items-center gap-2.5 flex-wrap">
                <h2 class="text-xl font-black text-gray-800 dark:text-gray-100">
                    {l('sudoku_possiblePokemonForCell')
                        .replace('{0}', String(rowIndex + 1))
                        .replace('{1}', String(colIndex + 1))}
                </h2>
                <span class="sudoku-solutions-count px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 dark:bg-emerald-900/60 text-emerald-800 dark:text-emerald-200 border border-emerald-300 dark:border-emerald-700">
                    {l('sudoku_validCount').replace('{0}', String(validPokemonList.length))}
                </span>
            </div>
            <button
                type="button"
                on:click={handleClose}
                class="sudoku-solutions-close w-8 h-8 rounded-full bg-gray-100 dark:bg-gray-700 hover:bg-gray-200 dark:hover:bg-gray-600 flex items-center justify-center text-gray-700 dark:text-gray-200 font-bold transition-colors cursor-pointer shrink-0"
                aria-label={l('close')}
            >
                ✕
            </button>
        </div>

        <!-- Row & Column Restrictions Banner -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-4">
            <div class="p-3 rounded-xl bg-blue-50 dark:bg-blue-950/60 border border-blue-200 dark:border-blue-800 flex items-center gap-3">
                <div class="min-w-0">
                    <span class="text-[11px] font-bold uppercase tracking-wider text-blue-600 dark:text-blue-400 block">
                        {l('sudoku_rowRestriction')} ({getCategoryLabel(rowRestriction)})
                    </span>
                    <span class="text-sm font-black text-gray-900 dark:text-gray-100 leading-snug break-words block">
                        {getRestrictionLabel(rowRestriction)}
                    </span>
                </div>
            </div>

            <div class="p-3 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 border border-indigo-200 dark:border-indigo-800 flex items-center gap-3">
                <div class="min-w-0">
                    <span class="text-[11px] font-bold uppercase tracking-wider text-indigo-600 dark:text-indigo-400 block">
                        {l('sudoku_colRestriction')} ({getCategoryLabel(colRestriction)})
                    </span>
                    <span class="text-sm font-black text-gray-900 dark:text-gray-100 leading-snug break-words block">
                        {getRestrictionLabel(colRestriction)}
                    </span>
                </div>
            </div>
        </div>

        <!-- Search Filter -->
        <div class="mb-3 relative z-30 sudoku-solutions-search-wrapper">
            <TextInput
                bind:this={searchInputRef}
                placeholder={l('sudoku_searchPlaceholder')}
                bind:value={searchQuery}
                autofocus={true}
            />
        </div>

        <!-- Scrollable List of All Valid Pokémon for this Cell -->
        <div class="sudoku-solutions-list flex-1 overflow-y-auto grid grid-cols-2 sm:grid-cols-3 gap-2 pr-1 max-h-72 border-t border-gray-100 dark:border-gray-700 pt-3">
            {#if filteredResults.length === 0}
                <div class="col-span-full py-8 text-center text-sm text-gray-500 dark:text-gray-400">
                    {l('sudoku_noValidPokemonFound')}
                </div>
            {:else}
                {#each filteredResults as pokemon (pokemon.id)}
                    {@const isUsed = uniquePokemonOnly && usedPokemonIds.has(pokemon.id)}
                    <button
                        type="button"
                        data-solution-pokemon-id={pokemon.id}
                        on:click={() => dispatch('inspectPokemon', { id: pokemon.id, name: pokemon.name })}
                        class="sudoku-solution-item flex items-center gap-2 p-2 rounded-xl border text-left transition-all cursor-pointer
                            {isUsed
                                ? 'bg-gray-100 dark:bg-gray-800/50 border-gray-300 dark:border-gray-700 opacity-60'
                                : 'bg-emerald-50/60 dark:bg-emerald-950/30 hover:bg-emerald-100 dark:hover:bg-emerald-900/50 border-emerald-200 dark:border-emerald-800 hover:border-emerald-400'}"
                    >
                        <img
                            src={getSpriteUrl(pokemon.id, pokemon.id > 1025 ? 'default' : 'home')}
                            alt={pokemon.name}
                            class="w-10 h-10 object-contain shrink-0"
                            loading="lazy"
                            on:error={(e) => {
                                const img = e.currentTarget as HTMLImageElement;
                                const fallback = getSpriteUrl(pokemon.id, 'default');
                                if (img.src !== fallback) img.src = fallback;
                            }}
                        />
                        <div class="min-w-0 flex-1">
                            <span class="text-xs font-bold text-gray-800 dark:text-gray-100 truncate block">
                                {pokemon.name}
                            </span>
                        </div>
                    </button>
                {/each}
            {/if}
        </div>
    </div>
</div>
