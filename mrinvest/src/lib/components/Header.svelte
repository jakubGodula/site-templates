<script lang="ts">
    import { onMount } from "svelte";

    let isScrolled = false;
    let isMenuOpen = false;

    function handleScroll() {
        isScrolled = window.scrollY > 50;
    }

    function toggleMenu() {
        isMenuOpen = !isMenuOpen;
    }

    onMount(() => {
        window.addEventListener("scroll", handleScroll);
        return () => window.removeEventListener("scroll", handleScroll);
    });
</script>

<header class:scrolled={isScrolled}>
    <div class="container header-content">
        <a href="/" class="logo">MIR INVEST</a>

        <button class="mobile-toggle" on:click={toggleMenu} aria-label="Menu">
            <span class="bar"></span>
            <span class="bar"></span>
            <span class="bar"></span>
        </button>

        <nav class:open={isMenuOpen}>
            <a href="/" on:click={() => (isMenuOpen = false)}>Start</a>
            <a href="/aktualna-oferta" on:click={() => (isMenuOpen = false)}
                >Co oferujemy</a
            >
            <a
                href="/zrealizowane-inwestycje"
                on:click={() => (isMenuOpen = false)}>Zrealizowane</a
            >
            <a href="/kupujemy-mieszkania" on:click={() => (isMenuOpen = false)}
                >Kupimy Mieszkanie</a
            >
            <a href="/o-nas" on:click={() => (isMenuOpen = false)}>O nas</a>
            <a
                href="/kontakt"
                class="btn-nav"
                on:click={() => (isMenuOpen = false)}>Kontakt</a
            >
        </nav>
    </div>
</header>

<style>
    header {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        z-index: 1000;
        transition:
            background-color 0.3s ease,
            padding 0.3s ease,
            box-shadow 0.3s ease;
        padding: 20px 0;
        color: var(--color-white);
    }

    header.scrolled {
        background-color: rgba(255, 255, 255, 0.95);
        color: var(--color-text);
        padding: 10px 0;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    }

    .header-content {
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .logo {
        font-family: var(--font-heading);
        font-size: 1.5rem;
        font-weight: 700;
        letter-spacing: 1px;
        text-transform: uppercase;
        color: inherit;
    }

    header.scrolled .logo {
        color: var(--color-secondary);
    }

    nav {
        display: flex;
        gap: 20px;
        align-items: center;
    }

    nav a {
        font-size: 0.9rem;
        font-weight: 500;
        letter-spacing: 0.5px;
        text-transform: uppercase;
        position: relative;
    }

    nav a::after {
        content: "";
        position: absolute;
        width: 0;
        height: 2px;
        bottom: -4px;
        left: 0;
        background-color: var(--color-primary);
        transition: width 0.3s ease;
    }

    nav a:hover::after {
        width: 100%;
    }

    .btn-nav {
        padding: 8px 20px;
        border: 2px solid var(--color-primary);
        border-radius: var(--radius-sm);
        transition: all 0.3s;
    }

    .btn-nav:hover {
        background-color: var(--color-primary);
        color: white !important;
    }

    header:not(.scrolled) .btn-nav:hover {
        color: white;
    }

    .mobile-toggle {
        display: none;
        flex-direction: column;
        gap: 6px;
        background: none;
        border: none;
        cursor: pointer;
    }

    .bar {
        width: 25px;
        height: 2px;
        background-color: currentColor;
    }

    @media (max-width: 900px) {
        .mobile-toggle {
            display: flex;
        }

        nav {
            position: absolute;
            top: 100%;
            left: 0;
            width: 100%;
            background-color: var(--color-white);
            flex-direction: column;
            padding: 20px;
            gap: 15px;
            transform: translateY(-100%); /* Hidden by default */
            opacity: 0;
            pointer-events: none;
            transition: all 0.3s ease;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        nav.open {
            transform: translateY(0);
            opacity: 1;
            pointer-events: all;
        }

        nav a {
            color: var(--color-text);
        }
    }
</style>
