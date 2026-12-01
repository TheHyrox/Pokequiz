<script lang="ts">
    /**
     * @brief Quiz end modal component
     * @description Modal displayed at end of quiz with score, correct answer, and action buttons
     */
    import { createEventDispatcher } from 'svelte';
    import { capitalizeFirst } from '../../../shared/utils/textUtils.js';
    import { getSpriteUrl } from '../../../shared/constants/sprites';
    import { getLabel } from '../../src/lib/translations';
    import Confetti from './Confetti.svelte';
    import PokedexMiniCardModal from './PokedexMiniCardModal.svelte';
    import type { PokemonOption } from '../../../shared/types';

    /** Whether quiz was won (true) or lost (false) */
    export let isWin: boolean;
    /** Final score achieved */
    export let score: number;
    /** Total questions in quiz (optional) */
    export let totalQuestions: number = 10;
    $: void totalQuestions;
    /** The correct answer for the current/last question */
    export let correctAnswer: PokemonOption;
    /** Current language code */
    export let languageCode: string;
    /** Game mode (determines if answer is shown) */
    export let gameMode: 'score' | 'infinite' | 'challenge' | 'hardcore' | 'pokedle' | 'number' = 'score';
    /** Whether retry is disabled (e.g. Daily Challenge can only be played once per day) */
    export let isDailyChallenge: boolean = false;
    /** Whether to display the answer section when the user wins */
    export let showAnswerOnWin: boolean = true;
    /** Whether to display a View Run / View Board button on non-daily end modals */
    export let showViewRunButton: boolean = false;

    let selectedPokedexPokemon: { id: number; name: string } | null = null;

    function openMiniCard(pokemon: { id: number; name: string }): void {
        if (pokemon && pokemon.id > 0) {
            selectedPokedexPokemon = pokemon;
        }
    }

    const dispatch = createEventDispatcher();

    /**
     * @brief Emits event for home action
     */
    function handleHome(): void {
        dispatch('home');
    }

    /**
     * @brief Handles keyboard events for the modal overlay
     */
    function handleKeyDown(event: KeyboardEvent): void {
        if (selectedPokedexPokemon) return;
        if (event.key === 'Escape') {
            handleClose();
        } else if (event.key === 'Enter') {
            if (isDailyChallenge) {
                handleClose();
            } else {
                handleRetry();
            }
        }
    }

    /**
     * @brief Emits event for settings/change mode action
     */
    function handleChangeSettings(): void {
        dispatch('changeSettings');
    }

    /**
     * @brief Emits event for retry action
     */
    function handleRetry(): void {
        dispatch('retry');
    }

    /**
     * @brief Emits event for closing modal without navigating
     */
    function handleClose(): void {
        dispatch('close');
    }

    $: spriteUrl = correctAnswer ? getSpriteUrl(correctAnswer.id, 'home') : '';
</script>

{#if isWin}
    <Confetti />
{/if}

<div 
    class="modal-overlay" 
    on:click|self={handleClose}
    on:keydown={handleKeyDown}
    role="button"
    tabindex="0"
    aria-label="Close modal"
>
    <div class="modal-content" class:win={isWin} class:lose={!isWin}>
        <!-- Header -->
        <div class="modal-header" class:win={isWin} class:lose={!isWin}>
            <h1 class="modal-title">
                {isWin ? getLabel(languageCode, 'youWin') : getLabel(languageCode, 'gameOver')}
            </h1>
        </div>

        <!-- Score Section / Win Message -->
        {#if (gameMode === 'pokedle' || gameMode === 'number') && isWin && correctAnswer}
            <div class="score-section bg-gradient-to-r from-green-50 to-emerald-50 dark:from-green-950/70 dark:to-emerald-950/70 border border-green-200 dark:border-green-700">
                <p class="text-center text-lg font-bold text-green-800 dark:text-green-200">
                    {getLabel(languageCode, 'pokedle_winWithGuesses')
                        .replace('{0}', gameMode === 'number' ? `#${String(correctAnswer.id).padStart(4, '0')} ${capitalizeFirst(correctAnswer.name)}` : capitalizeFirst(correctAnswer.name))
                        .replace('{1}', String(score))}
                </p>
            </div>
        {:else}
            <!-- Score Section -->
            <div class="score-section">
                <div class="score-display">
                    <p class="score-label">{getLabel(languageCode, 'finalScore')}</p>
                    <p class="score-value">{score}</p>
                </div>
            </div>
        {/if}

        <!-- Correct Answer Section (clickable to open Pokédex Mini-Card) -->
        {#if correctAnswer && correctAnswer.id > 0 && (!isWin || showAnswerOnWin)}
            <div class="answer-section">
                <p class="answer-label">{getLabel(languageCode, 'correctAnswer')}:</p>
                <button
                    type="button"
                    on:click={() => openMiniCard(correctAnswer)}
                    class="answer-card w-full cursor-pointer text-center"
                    title={getLabel(languageCode, 'clickPokemonForInfo')}
                >
                    <img
                        src={spriteUrl}
                        alt={correctAnswer.name}
                        class="answer-sprite"
                    />
                    <p class="answer-name">
                        {#if gameMode === 'number'}
                            #{String(correctAnswer.id).padStart(4, '0')} {capitalizeFirst(correctAnswer.name)}
                        {:else}
                            {capitalizeFirst(correctAnswer.name)}
                        {/if}
                    </p>
                    <span class="mt-2 inline-flex items-center gap-1 text-xs font-semibold text-purple-600 dark:text-purple-300 bg-purple-100/80 dark:bg-purple-900/50 px-2.5 py-1 rounded-full">
                        📖 {getLabel(languageCode, 'pokedexMiniCard')}
                    </span>
                </button>
            </div>
        {/if}

        <!-- Action Buttons -->
        <div class="action-buttons">
            <button
                on:click={handleHome}
                class="action-btn"
            >
                {getLabel(languageCode, 'home')}
            </button>

            <button
                on:click={handleChangeSettings}
                class="action-btn"
            >
                {getLabel(languageCode, 'changeSettings')}
            </button>

            {#if isDailyChallenge}
                <button
                    on:click={handleClose}
                    class="action-btn view-run-btn"
                >
                    {getLabel(languageCode, 'dailyViewRun')}
                </button>
            {:else}
                {#if showViewRunButton}
                    <button
                        on:click={handleClose}
                        class="action-btn view-run-btn"
                    >
                        {getLabel(languageCode, 'dailyViewRun')}
                    </button>
                {/if}
                <button
                    on:click={handleRetry}
                    class="action-btn retry-btn"
                >
                    {getLabel(languageCode, 'retry')}
                </button>
            {/if}
        </div>
    </div>
</div>

{#if selectedPokedexPokemon}
    <PokedexMiniCardModal
        pokemonId={selectedPokedexPokemon.id}
        pokemonName={selectedPokedexPokemon.name}
        {languageCode}
        on:close={() => { selectedPokedexPokemon = null; }}
    />
{/if}

<style lang="postcss">
    .modal-overlay {
        @apply fixed inset-0 bg-black/50 flex items-center justify-center p-4 z-50;
        backdrop-filter: blur(4px);
    }

    .modal-content {
        @apply bg-white rounded-2xl shadow-2xl max-w-md w-full p-8;
        @apply transform transition-all duration-300 ease-out;
        animation: modalSlideIn 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .modal-header {
        @apply text-center mb-6;
        min-height: 80px;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .modal-header.win {
        @apply bg-gradient-to-r from-green-100 to-emerald-100 rounded-xl;
    }

    .modal-header.lose {
        @apply bg-gradient-to-r from-red-100 to-orange-100 rounded-xl;
    }

    .modal-title {
        @apply text-3xl font-black text-center;
    }

    .modal-header.win .modal-title {
        @apply text-green-600;
    }

    .modal-header.lose .modal-title {
        @apply text-red-600;
    }

    .score-section {
        @apply bg-gradient-to-r from-blue-50 to-indigo-50 rounded-xl p-6 mb-6;
    }

    .score-display {
        @apply text-center;
    }

    .score-label {
        @apply text-gray-600 text-sm font-semibold uppercase tracking-wide mb-2;
    }

    .score-value {
        @apply text-5xl font-black text-blue-600 mb-1;
    }

    .answer-section {
        @apply mb-6;
    }

    .answer-label {
        @apply text-sm font-semibold text-gray-700 uppercase tracking-wide mb-3 block;
    }

    .answer-card {
        @apply bg-gradient-to-br from-purple-50 to-pink-50 rounded-xl p-6;
        @apply border-2 border-purple-200 flex flex-col items-center;
        @apply transition-transform duration-300;
    }

    .answer-card:hover {
        @apply scale-105;
    }

    .answer-sprite {
        @apply max-w-xs max-h-40 mb-3;
        image-rendering: pixelated;
        image-rendering: -moz-crisp-edges;
        image-rendering: crisp-edges;
    }

    .answer-name {
        @apply text-xl font-bold text-purple-700;
    }

    .action-buttons {
        @apply flex gap-3;
    }

    .action-btn {
        @apply flex-1 py-3 px-4 rounded-lg font-bold text-sm text-white;
        @apply transition-colors duration-200;
        @apply border-none cursor-pointer;
    }

    .action-btn:nth-child(1) {
        @apply bg-gray-500;
    }

    .action-btn:nth-child(1):hover {
        @apply bg-gray-600;
    }

    .action-btn:nth-child(2) {
        @apply bg-amber-500;
    }

    .action-btn:nth-child(2):hover {
        @apply bg-amber-600;
    }

    .action-btn:nth-child(3) {
        @apply bg-blue-500;
    }

    .action-btn:nth-child(3):hover {
        @apply bg-blue-600;
    }

    .action-btn:active {
        @apply scale-95;
    }

    @keyframes modalSlideIn {
        from {
            opacity: 0;
            transform: scale(0.95) translateY(20px);
        }
        to {
            opacity: 1;
            transform: scale(1) translateY(0);
        }
    }
</style>
