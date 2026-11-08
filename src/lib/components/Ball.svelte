<script lang="ts">
    import type { BallState } from "$lib/match";

    // Yellow, blue, red, purple, orange, green, maroon, black, yellow stripe
    const COLORS = [
        "#F5C211",
        "#1E4FB5",
        "#D7262C",
        "#5B2A86",
        "#F07A1A",
        "#13804A",
        "#7A1E22",
        "#151515",
        "#F5C211",
    ];

    interface Props {
        number: number;
        state: BallState;
        // Name of the player whose turn it was when the ball was made or
        // went dead
        byName?: string | undefined;
        // A locked ball is one the opponent made or killed this rack
        locked?: boolean;
        onClick: () => void;
    }

    let { number, state, byName, locked = false, onClick }: Props = $props();

    const LABELS: Record<BallState, string> = {
        available: "on table",
        sunk: "made",
        dead: "dead",
    };
    let label = $derived(
        !byName
            ? LABELS[state]
            : state === "sunk"
              ? `made by ${byName}`
              : `dead on ${byName}'s turn`,
    );
    // The opponent's balls show their initial instead of a check or cross
    let badge = $derived(
        locked && byName
            ? byName.charAt(0).toUpperCase()
            : state === "sunk"
              ? "✓"
              : "✗",
    );
</script>

<button
    type="button"
    class="ball"
    onclick={onClick}
    disabled={locked}
    aria-label="{number} ball, {label}{locked ? ', locked' : ''}"
>
    <span
        class="ball-body"
        class:striped={number > 8}
        class:made={state === "sunk"}
        class:dead={state === "dead"}
        style:--ball-color={COLORS[number - 1]}
    >
        <span class="ball-number">{number}</span>
    </span>

    {#if state !== "available"}
        <span
            class="status-badge"
            class:made-badge={state === "sunk"}
            class:dead-badge={state === "dead"}
            class:opponent={locked}
            aria-hidden="true">{badge}</span
        >
    {/if}
</button>

<style>
    .ball {
        position: relative;
        /* The height cap keeps the whole scoring screen on short phones */
        width: min(100px, 26vw, 14dvh);
        aspect-ratio: 1;
        padding: 0;
        border: none;
        border-radius: 50%;
        background: none;
        cursor: pointer;
        -webkit-tap-highlight-color: transparent;
        transition: transform 0.1s ease;
    }

    /* The opponent's balls shrink inside a dashed ring */
    .ball:disabled {
        cursor: not-allowed;
        outline: 2px dashed var(--bs-secondary-color);
        outline-offset: -2px;
    }

    .ball:disabled .ball-body {
        opacity: 0.25;
        transform: scale(0.72);
    }

    .ball:not(:disabled):active {
        transform: scale(0.94);
    }

    .ball:focus-visible {
        outline: 3px solid #0d6efd;
        outline-offset: 4px;
    }

    .ball-body {
        position: absolute;
        inset: 0;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
        background: radial-gradient(
            circle at 45% 40%,
            var(--ball-color) 45%,
            color-mix(in srgb, var(--ball-color) 55%, black) 100%
        );
        box-shadow:
            0 6px 10px rgba(0, 0, 0, 0.35),
            inset -6px -8px 14px rgba(0, 0, 0, 0.3);
        transition:
            opacity 0.2s ease,
            filter 0.2s ease,
            transform 0.2s ease;
    }

    .ball-body.striped {
        background: linear-gradient(
            to bottom,
            #f8f6ef 0 24%,
            var(--ball-color) 24% 76%,
            #f8f6ef 76% 100%
        );
        box-shadow:
            0 6px 10px rgba(0, 0, 0, 0.35),
            inset -6px -8px 16px rgba(0, 0, 0, 0.35);
    }

    /* A faint rim so the 8 and dark balls stand out on a dark page */
    :global([data-bs-theme="dark"]) .ball-body {
        outline: 1px solid rgba(255, 255, 255, 0.2);
    }

    .ball-body.made {
        opacity: 0.4;
    }

    .ball-body.dead {
        opacity: 0.35;
        filter: grayscale(1);
    }

    .ball-number {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 46%;
        aspect-ratio: 1;
        border-radius: 50%;
        background: #fff;
        color: #111;
        font-weight: 700;
        font-size: clamp(1rem, 4.5vw, 1.5rem);
        line-height: 1;
        box-shadow: inset 0 1px 3px rgba(0, 0, 0, 0.25);
    }

    .status-badge {
        position: absolute;
        top: -2%;
        right: -2%;
        display: flex;
        align-items: center;
        justify-content: center;
        width: 36%;
        aspect-ratio: 1;
        border: 3px solid #fff;
        border-radius: 50%;
        color: #fff;
        font-weight: 700;
        font-size: clamp(0.9rem, 4vw, 1.3rem);
        line-height: 1;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
    }

    .made-badge {
        --badge-color: #198754;
    }

    .dead-badge {
        --badge-color: #dc3545;
    }

    .status-badge {
        background: var(--badge-color);
    }

    /* Outlined instead of filled, so the opponent's balls read differently
       from your own at a glance */
    .status-badge.opponent {
        border-color: var(--badge-color);
        background: var(--bs-body-bg);
        color: var(--badge-color);
    }
</style>
