<script>
    import Hero from "$lib/components/Hero.svelte";
    import ImageTextSection from "$lib/components/ImageTextSection.svelte";
    import FeaturesGrid from "$lib/components/FeaturesGrid.svelte";
    import FAQ from "$lib/components/FAQ.svelte";
    import ContactForm from "$lib/components/ContactForm.svelte";

    const placeholderHero =
        "https://placehold.co/1920x1080/1a1a1a/c5a47e?text=MIR+INVEST";

    // Feature sections data
    const features = [
        {
            title: "Słoneczne pomieszczenia",
            text: "Dobrze zaprojektowany układ lokali oraz duże przeszklenia gwarantują przestrzenie pełne naturalnego światła o każdej porze dnia, co wpływa pozytywnie na samopoczucie mieszkańców i zmniejsza zużycie energii.",
            image: "https://placehold.co/800x600/e0e0e0/333333?text=Sloneczne+Wnetrza",
            reversed: false,
        },
        {
            title: "Prywatne ogrody",
            text: "Doskonałe miejsce do odpoczynku na świeżym powietrzu, uprawy roślin, zabaw z dziećmi czy spotkań z bliskimi. Własny kawałek zieleni w mieście to luksus, na który Cię stać.",
            image: "https://placehold.co/800x600/e0e0e0/333333?text=Prywatne+Ogrody",
            reversed: true,
        },
        {
            title: "Dopasowany projekt",
            text: "Klienci mogą bardzo komfortowo dopasować przestrzeń mieszkalną do swoich indywidualnych potrzeb. Oferujemy możliwość konsultacji z architektem wnętrz na etapie budowy.",
            image: "https://placehold.co/800x600/e0e0e0/333333?text=Projekt",
            reversed: false,
        },
    ];
</script>

<svelte:head>
    <title>MIR INVEST - Nowoczesne domy</title>
    <meta
        name="description"
        content="Mir Invest buduje nowoczesne domy w segmencie premium. Najwyższa jakość i komfort mieszkania."
    />
</svelte:head>

<Hero image={placeholderHero} />

<section id="co-oferujemy">
    {#each features as feature}
        <ImageTextSection
            title={feature.title}
            text={feature.text}
            image={feature.image}
            reversed={feature.reversed}
        />
    {/each}
</section>

<FeaturesGrid />

<FAQ />

<ContactForm />

<style>
    /* Add any page-specific spacing if needed, though components handle their own padding */
</style>
