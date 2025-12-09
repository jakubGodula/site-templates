<script>
    export let title;
    export let text;
    export let image = "https://placehold.co/600x400"; // Fallback
    export let reversed = false;
</script>

<section class="section image-text-section">
    <div class="container grid-layout" class:reversed>
        <div class="image-col">
            <img src={image} alt={title} loading="lazy" />
        </div>
        <div class="text-col">
            <h3>{title}</h3>
            <p>{text}</p>
        </div>
    </div>
</section>

<style>
    .grid-layout {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 60px;
        align-items: center;
    }

    .grid-layout.reversed .image-col {
        order: 2;
    }

    .grid-layout.reversed .text-col {
        order: 1;
    }

    .image-col img {
        width: 100%;
        border-radius: var(--radius-sm);
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
        transition: transform 0.5s ease;
    }

    .image-col:hover img {
        transform: scale(1.02);
    }

    .text-col h3 {
        color: var(--color-primary);
        font-size: 2rem;
        margin-bottom: 20px;
    }

    .text-col p {
        font-size: 1.1rem;
        color: var(--color-text-light);
        line-height: 1.8;
    }

    @media (max-width: 900px) {
        .grid-layout {
            grid-template-columns: 1fr;
            gap: 40px;
        }

        .grid-layout.reversed .image-col {
            order: 0;
        }

        .grid-layout.reversed .text-col {
            order: 1;
        }
    }
</style>
