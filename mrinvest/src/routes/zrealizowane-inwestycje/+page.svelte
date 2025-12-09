<script>
    import Hero from "$lib/components/Hero.svelte";

    const placeholderHero =
        "https://placehold.co/1920x600/1a1a1a/c5a47e?text=Zrealizowane+Inwestycje";

    const investments = [
        {
            title: "Warszawa ul. Porannej Rosy 6 i 6a",
            image: "https://placehold.co/1200x800/e0e0e0/333333?text=Porannej+Rosy",
        },
        {
            title: "Warszawa ul. Bohuna 10 i 12",
            image: "https://placehold.co/1200x800/e0e0e0/333333?text=Bohuna",
        },
        {
            title: "Marki ul. Bandurskiego 35",
            image: "https://placehold.co/1200x800/e0e0e0/333333?text=Bandurskiego",
        },
        {
            title: "Warszawa ul. Ostródzka",
            image: "https://placehold.co/1200x800/e0e0e0/333333?text=Ostrozka",
        },
    ];
</script>

<svelte:head>
    <title>Zrealizowane Inwestycje - MIR INVEST</title>
</svelte:head>

<Hero
    image={placeholderHero}
    title="Zrealizowane Inwestycje"
    subtitle="Nasze dotychczasowe realizacje"
/>

<section class="section">
    <div class="container investment-grid">
        {#each investments as item}
            <div class="investment-card">
                <div class="image-wrapper">
                    <img src={item.image} alt={item.title} loading="lazy" />
                    <div class="overlay">
                        <h3>{item.title}</h3>
                    </div>
                </div>
            </div>
        {/each}
    </div>
</section>

<style>
    .investment-grid {
        display: grid;
        grid-template-columns: 1fr;
        gap: 60px;
    }

    .investment-card {
        position: relative;
        border-radius: var(--radius-sm);
        overflow: hidden;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        cursor: default;
    }

    .image-wrapper {
        position: relative;
        width: 100%;
        height: 500px;
        overflow: hidden;
    }

    .image-wrapper img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        transition: transform 0.7s ease;
    }

    .investment-card:hover .image-wrapper img {
        transform: scale(1.05);
    }

    .overlay {
        position: absolute;
        bottom: 0;
        left: 0;
        width: 100%;
        background: linear-gradient(to top, rgba(0, 0, 0, 0.8), transparent);
        padding: 40px;
        display: flex;
        align-items: flex-end;
        height: 50%;
    }

    .overlay h3 {
        color: var(--color-white);
        margin: 0;
        font-size: 2rem;
        text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        transform: translateY(0);
        transition: transform 0.3s ease;
    }

    .investment-card:hover .overlay h3 {
        transform: translateY(-5px);
        color: var(--color-primary);
    }

    @media (max-width: 768px) {
        .image-wrapper {
            height: 350px;
        }

        .overlay h3 {
            font-size: 1.5rem;
        }
    }
</style>
