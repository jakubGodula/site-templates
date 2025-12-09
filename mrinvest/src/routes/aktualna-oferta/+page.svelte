<script>
    import Hero from "$lib/components/Hero.svelte";
    import ImageTextSection from "$lib/components/ImageTextSection.svelte";
    import FeaturesGrid from "$lib/components/FeaturesGrid.svelte";
    import ContactForm from "$lib/components/ContactForm.svelte";

    const placeholderHero =
        "https://placehold.co/1920x600/1a1a1a/c5a47e?text=Blizniak+Wilanow";

    const sections = [
        {
            title: "Wnętrza Domów",
            text: "Wszystkie wnętrza w inwestycji łączą funkcjonalność i komfort użytkowania. We wszystkich domach nasi architekci zaprojektowali przestronny salon, każdy dom posiada również wygodny garaż w bryle budynku. Domy przedzielone są podwójnymi ścianami które zapewniają wyciszenie i intymność. Jesteśmy pewni, że domy spełnią oczekiwania par oraz rodzin.",
            image: "https://placehold.co/800x600/e0e0e0/333333?text=Wnetrza+Domow",
            reversed: false,
        },
        {
            title: "Przestronne Domy",
            text: "Domy trzykondygnacyjne zostały zaprojektowane z myślą o rodzinach, a także wszystkich osobach, które potrzebują więcej przestrzeni. Cztery sypialnie, dwie łazienki i osobne WC sprawiają, że codzienne przebywanie w domu będzie komfortowe. Sypialnie zostały zaprojektowane w taki sposób, aby ich urządzanie było proste i intuicyjne, a jednocześnie zostawiało przestrzeń dla kreatywności. Dodatkowym atutem jest poddasze które można zaadaptować według własnych potrzeb na dodatkowy pokój z łazienką lub strefę rozrywki.",
            image: "https://placehold.co/800x600/e0e0e0/333333?text=Przestronne+Domy",
            reversed: true,
        },
    ];

    const features = [
        { title: "Bezpieczeństwo", icon: "🛡️" },
        { title: "Komfort", icon: "🛋️" },
        { title: "Natura", icon: "🌳" },
    ];
</script>

<svelte:head>
    <title>Bliźniak Wilanów - Oferta - MIR INVEST</title>
</svelte:head>

<Hero
    image={placeholderHero}
    title="Bliźniak Wilanów"
    subtitle="Wkrótce informacje o ofercie"
/>

<section class="page-content">
    {#each sections as section}
        <ImageTextSection
            title={section.title}
            text={section.text}
            image={section.image}
            reversed={section.reversed}
        />
    {/each}

    <FeaturesGrid {features} />

    <div class="section partner-section text-center">
        <div class="container">
            <h3>Współpracujemy z najlepszymi</h3>
            <p>Budowę zaopatruje w materiały firma Mir Bud bis z Kobyłki.</p>
            <a
                href="http://mirbudbis.pl/"
                target="_blank"
                rel="noopener noreferrer"
                class="partner-link">MirBudBis.pl</a
            >
        </div>
    </div>
</section>

<ContactForm />

<style>
    .partner-section {
        background-color: var(--color-bg-alt);
        padding: 60px 0;
    }

    .partner-section h3 {
        color: var(--color-primary);
        margin-bottom: 1rem;
    }

    .partner-link {
        display: inline-block;
        margin-top: 1rem;
        color: var(--color-secondary);
        font-weight: 700;
        text-decoration: underline;
    }

    .partner-link:hover {
        color: var(--color-primary);
    }
</style>
