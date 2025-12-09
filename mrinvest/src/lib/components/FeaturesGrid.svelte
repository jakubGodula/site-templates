<script>
    export let features = [
        { title: "Niezależność", icon: "🏠" },
        { title: "Natura", icon: "🌳" },
        { title: "Komfort", icon: "🛋️" },
        { title: "Bezpieczeństwo", icon: "🛡️" },
    ];
</script>

<section class="section features-grid-section">
    <div class="container text-center">
        <h2>Nowoczesne domy</h2>
        <div class="features-grid">
            {#each features as feature}
                <div class="feature-card">
                    <div class="icon">{feature.icon}</div>
                    <h4>{feature.title}</h4>
                </div>
            {/each}
        </div>
    </div>
</section>

<style>
    .features-grid-section {
        background-color: var(--color-bg-alt);
    }

    .features-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 30px;
        margin-top: 50px;
    }

    .feature-card {
        background: var(--color-white);
        padding: 40px 20px;
        border-radius: var(--radius-md);
        box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        transition:
            transform 0.3s ease,
            box-shadow 0.3s ease;
    }

    .feature-card:hover {
        transform: translateY(-5px);
        box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
    }

    .icon {
        font-size: 3rem;
        margin-bottom: 20px;
        display: inline-block;
    }

    h4 {
        margin-bottom: 0;
        color: var(--color-secondary);
        font-size: 1.25rem;
    }
</style>
