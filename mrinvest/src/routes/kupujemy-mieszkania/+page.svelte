<script>
    import Hero from "$lib/components/Hero.svelte";
    import ContactForm from "$lib/components/ContactForm.svelte";

    const placeholderHero =
        "https://placehold.co/1920x600/1a1a1a/c5a47e?text=Kupujemy+Mieszkania";

    const whatWeBuy = [
        "Skupujemy głównie mieszkania i domy, najczęściej w stanie do remontu.",
        "Nie korzystamy z kredytów bankowych, zawsze płacimy natychmiast po sprzedaży.",
        "Nie boimy się skomplikowanych sytuacji prawnych.",
        "Bierzemy pod uwagę Warszawę jak i okolice.",
    ];

    const whenToSell = [
        "Gdy zależy Ci na szybkiej i sprawnej sprzedaży Twojej nieruchomości – bez względu na to czy jest to mieszkanie, dom czy budynek komercyjny.",
        "Kiedy mieszkasz z dala od nieruchomości przeznaczonej do sprzedaży i nie masz czasu lub możliwości, aby się tym zajmować.",
        "Gdy odziedziczyłeś/aś mieszkanie lub dom, którego nie potrzebujesz.",
        "Jeżeli masz udziały w nieruchomości i nie możesz dojść do porozumienia z pozostałymi współwłaścicielami.",
        "Gdy nieruchomość nadaje się do generalnego remontu i przez to ciężko znaleźć chętnego na zakup.",
        "Gdy sam proces sprzedaży wydaje się zbyt długi i skomplikowany.",
    ];
</script>

<svelte:head>
    <title>Skup Mieszkań - MIR INVEST</title>
</svelte:head>

<Hero
    image={placeholderHero}
    title="Kupujemy Mieszkania"
    subtitle="Szybka transakcja, płatność gotówką, pomoc prawna"
/>

<section class="section">
    <div class="container content-grid">
        <div class="content-col">
            <h2>Jak działamy?</h2>
            <ul class="feature-list">
                {#each whatWeBuy as item}
                    <li>
                        <span class="bullet">✓</span>
                        <span>{item}</span>
                    </li>
                {/each}
            </ul>

            <div class="highlight-box">
                <h4>Zadzwoń do nas</h4>
                <p class="phone">+48 517 617 691</p>
                <p>email: MirInvestBiuro@gmail.com</p>
            </div>
        </div>

        <div class="content-col">
            <h2>Kiedy warto skorzystać?</h2>
            <ul class="feature-list">
                {#each whenToSell as item}
                    <li>
                        <span class="bullet">•</span>
                        <span>{item}</span>
                    </li>
                {/each}
            </ul>
        </div>
    </div>
</section>

<ContactForm />

<style>
    .content-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 60px;
    }

    h2 {
        color: var(--color-primary);
        margin-bottom: 30px;
    }

    .feature-list {
        list-style: none;
        margin-bottom: 40px;
    }

    .feature-list li {
        display: flex;
        gap: 15px;
        margin-bottom: 20px;
        font-size: 1.1rem;
        color: var(--color-text-light);
    }

    .bullet {
        color: var(--color-primary);
        font-weight: bold;
        font-size: 1.2rem;
    }

    .highlight-box {
        background-color: var(--color-secondary);
        color: var(--color-white);
        padding: 30px;
        border-radius: var(--radius-sm);
        text-align: center;
    }

    .highlight-box h4 {
        color: var(--color-primary);
        margin-bottom: 10px;
    }

    .phone {
        font-size: 1.5rem;
        font-weight: 700;
        margin-bottom: 5px;
    }

    @media (max-width: 900px) {
        .content-grid {
            grid-template-columns: 1fr;
            gap: 40px;
        }
    }
</style>
