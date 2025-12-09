<script>
    import Hero from "$lib/components/Hero.svelte";
    import ImageTextSection from "$lib/components/ImageTextSection.svelte";

    const placeholderHero =
        "https://placehold.co/1920x600/1a1a1a/c5a47e?text=O+Nas";

    // Using placeholder for abstract/tech visuals
    const imagePasja =
        "https://placehold.co/800x600/e0e0e0/333333?text=Pasja+i+Zaangazowanie";
    const imageEkonomia =
        "https://placehold.co/800x600/e0e0e0/333333?text=Ekonomia+i+Ekologia";
</script>

<svelte:head>
    <title>O nas - MIR INVEST</title>
</svelte:head>

<Hero
    image={placeholderHero}
    title="O Nas"
    subtitle="Najwyższa jakość i komfort mieszkania"
/>

<section class="section about-intro">
    <div class="container text-center">
        <h2>MIR INVEST Sp. z o.o.</h2>
        <p class="lead">
            Firma Mir Invest sp. z o.o. powstała by realizować projekty
            deweloperskie segmentu premium.
        </p>
    </div>
</section>

<ImageTextSection
    title="Pasja i zaangażowanie"
    text="Firma Mir Invest sp. z.o.o powstała w 2021r. by realizować projekty deweloperskie segmentu premium. Założycielka Mirosława Michalska jest również właścicielem firmy „Mir-Invest Mirosława Michalska” działającej od 1994r. w branży budowlanej i deweloperskiej. Przejmując tradycje i doświadczenie stawiamy na funkcjonalność, jakość i nowoczesność. Jako deweloper firma organizuje kompleksowy proces budowy, wraz ze sprzedażą nieruchomości. Budowanie to nie tylko praca ale nasza pasja."
    image={imagePasja}
    reversed={false}
/>

<ImageTextSection
    title="Ekonomia i Ekologia"
    text="Dzięki wieloletniemu doświadczeniu, odważnym pomysłom i świeżemu spojrzeniu, jesteśmy w stanie zaoferować naszym klientom mieszkania i domy, które stanowią odpowiedź na ich oczekiwania, a często również spełnienie marzeń. Naszym celem jest regularne oddawanie do użytku wysokiej klasy domów, które powstają z materiałów w dobrym gatunku, a dzięki ciekawym koncepcjom i odważnym pomysłom wzbogacają miejską architekturę."
    image={imageEkonomia}
    reversed={true}
/>

<section class="section local-brand">
    <div class="container text-center">
        <h4>LOKALNA MARKA</h4>
        <p>
            Jesteśmy dumni z bycia częścią lokalnej społeczności i budowania jej
            przyszłości.
        </p>
    </div>
</section>

<style>
    .about-intro .lead {
        font-size: 1.5rem;
        color: var(--color-text-light);
        max-width: 800px;
        margin: 0 auto;
    }

    .local-brand {
        background-color: var(--color-bg-alt);
    }

    .local-brand h4 {
        color: var(--color-primary);
        font-size: 2rem;
        margin-bottom: 20px;
        letter-spacing: 2px;
    }
</style>
