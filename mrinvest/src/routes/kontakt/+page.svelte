<script>
    import Hero from "$lib/components/Hero.svelte";
    import ContactForm from "$lib/components/ContactForm.svelte";

    const placeholderHero =
        "https://placehold.co/1920x600/1a1a1a/c5a47e?text=Kontakt";
</script>

<svelte:head>
    <title>Kontakt - MIR INVEST</title>
</svelte:head>

<Hero
    image={placeholderHero}
    title="Kontakt"
    subtitle="Zapraszamy do kontaktu z nami"
/>

<section class="section">
    <div class="container contact-grid">
        <div class="contact-info">
            <h2>Dane Kontaktowe</h2>

            <div class="info-block">
                <h3>MIR INVEST Sp. z o.o.</h3>
                <p>ul. Twarda 18</p>
                <p>00-105 Warszawa</p>
            </div>

            <div class="info-block">
                <h4>Kontakt Bezpośredni</h4>
                <p class="phone">
                    <a href="tel:+48517617691">+48 517 617 691</a>
                </p>
                <p class="email">
                    <a href="mailto:MirInvestBiuro@gmail.com"
                        >MirInvestBiuro@gmail.com</a
                    >
                </p>
            </div>

            <div class="info-block registration-data">
                <h4>Dane Rejestrowe</h4>
                <p><strong>NIP:</strong> 5252853839</p>
                <p><strong>KRS:</strong> 0000887120</p>
                <p><strong>REGON:</strong> 388346887</p>
            </div>

            <div class="social-links">
                <!-- Links usually go to actual profiles, using placeholders based on analysis -->
                <a href="#" class="social-icon">Facebook</a>
                <a href="#" class="social-icon">Instagram</a>
            </div>
        </div>

        <div class="map-wrapper">
            <iframe
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                src="https://maps.google.com/maps?q=ul.+Twarda+18,+00-105+Warszawa&t=&z=15&ie=UTF8&iwloc=&output=embed"
                title="Lokalizacja firmy MIR INVEST"
            ></iframe>
        </div>
    </div>
</section>

<ContactForm />

<style>
    .contact-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 60px;
        margin-bottom: 60px;
    }

    .contact-info h2 {
        color: var(--color-primary);
        margin-bottom: 30px;
    }

    .info-block {
        margin-bottom: 30px;
    }

    .info-block h3 {
        font-size: 1.5rem;
        margin-bottom: 10px;
    }

    .info-block h4 {
        color: var(--color-text-light);
        font-size: 1.1rem;
        margin-bottom: 10px;
        text-transform: uppercase;
        letter-spacing: 1px;
    }

    .phone a {
        font-size: 1.5rem;
        font-weight: 700;
        color: var(--color-text);
        text-decoration: none;
    }

    .email a {
        color: var(--color-primary);
        text-decoration: none;
        font-size: 1.1rem;
    }

    .registration-data p {
        margin-bottom: 5px;
        font-size: 0.9rem;
        color: var(--color-text-light);
    }

    .map-wrapper {
        border-radius: var(--radius-sm);
        overflow: hidden;
        box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
    }

    .map-wrapper img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        min-height: 400px;
    }

    .social-links {
        display: flex;
        gap: 15px;
        margin-top: 20px;
    }

    .social-icon {
        padding: 8px 16px;
        border: 1px solid var(--color-border);
        border-radius: 4px;
        text-decoration: none;
        color: var(--color-text);
        transition: all 0.3s ease;
    }

    .social-icon:hover {
        background-color: var(--color-primary);
        color: var(--color-white);
        border-color: var(--color-primary);
    }

    @media (max-width: 900px) {
        .contact-grid {
            grid-template-columns: 1fr;
            gap: 40px;
        }
    }
</style>
