<script>
    export let title = "Budowa Wyjątkowych Domów";
    export let subtitle = "Najwyższa jakość i komfort mieszkania";
    export let image = "/hero-bg.jpg"; // Placeholder, need to check if we can get a real one or use a gradient
</script>

<section
    class="hero"
    style="background-image: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('{image}');"
>
    <div class="container hero-content">
        <h4>MIR INVEST</h4>
        <h1>{title}</h1>
        <p>{subtitle}</p>
        <div class="cta-group">
            <a href="/kontakt" class="btn">Skontaktuj się</a>
            <a href="/aktualna-oferta" class="btn btn-outline">Zobacz ofertę</a>
        </div>
    </div>
</section>

<style>
    .hero {
        height: 100vh;
        background-size: cover;
        background-position: center;
        background-attachment: fixed; /* Parallax effect */
        display: flex;
        align-items: center;
        justify-content: center;
        text-align: center;
        color: var(--color-white);
        position: relative;
    }

    .hero-content {
        max-width: 800px;
        padding-top: 60px; /* Offset for header */
        animation: fadeInUp 1s ease-out;
    }

    .hero h4 {
        color: var(--color-primary);
        font-family: var(--font-body);
        font-weight: 700;
        letter-spacing: 2px;
        text-transform: uppercase;
        margin-bottom: 1rem;
        font-size: 1.2rem;
    }

    .hero h1 {
        color: var(--color-white);
        font-size: 3.5rem;
        margin-bottom: 1.5rem;
    }

    .hero p {
        font-size: 1.25rem;
        margin-bottom: 2.5rem;
        font-weight: 300;
        opacity: 0.9;
    }

    .cta-group {
        display: flex;
        gap: 20px;
        justify-content: center;
    }

    /* Override outline btn for dark background */
    .btn-outline {
        border-color: var(--color-white);
        color: var(--color-white);
    }

    .btn-outline:hover {
        background-color: var(--color-white);
        color: var(--color-secondary);
    }

    @keyframes fadeInUp {
        from {
            opacity: 0;
            transform: translateY(20px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    @media (max-width: 768px) {
        .hero h1 {
            font-size: 2.5rem;
        }
        .cta-group {
            flex-direction: column;
            gap: 15px;
        }
    }
</style>
