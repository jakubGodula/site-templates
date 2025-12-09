<script>
    import { slide } from "svelte/transition";

    export let faqs = [
        {
            question: "Czy każdy dom ma oddzielną księgę wieczystą?",
            answer: "Tak, każdy dom (lokal) posiada odrębną księgę wieczystą z notarialnie zapisanym prawem do wyłącznego korzystania z gruntu przypisanego do danego domu.",
        },
        {
            question: "Kiedy domy będą gotowe?",
            answer: "Zapraszamy do kontaktu w celu uzyskania najnowszych informacji o harmonogramie prac i terminach oddania inwersycji.",
        },
        {
            question: "Jakie media są doprowadzone?",
            answer: "Do budynków doprowadzona jest: kanalizacja, prąd, woda oraz gaz.",
        },
    ];

    let activeIndex = 0;

    function toggle(index) {
        activeIndex = activeIndex === index ? -1 : index;
    }
</script>

<section class="section faq-section">
    <div class="container">
        <h2 class="text-center">Pytania i odpowiedzi</h2>
        <div class="faq-list">
            {#each faqs as faq, i}
                <div class="faq-item" class:active={activeIndex === i}>
                    <button class="faq-question" on:click={() => toggle(i)}>
                        {faq.question}
                        <span class="indicator"
                            >{activeIndex === i ? "−" : "+"}</span
                        >
                    </button>
                    {#if activeIndex === i}
                        <div class="faq-answer" transition:slide>
                            <div class="inner-answer">
                                {faq.answer}
                            </div>
                        </div>
                    {/if}
                </div>
            {/each}
        </div>
    </div>
</section>

<style>
    .faq-list {
        max-width: 800px;
        margin: 50px auto 0;
    }

    .faq-item {
        border-bottom: 1px solid #eee;
    }

    .faq-question {
        width: 100%;
        text-align: left;
        padding: 20px;
        font-size: 1.1rem;
        font-weight: 600;
        color: var(--color-secondary);
        display: flex;
        justify-content: space-between;
        align-items: center;
        transition: color 0.3s;
    }

    .faq-question:hover {
        color: var(--color-primary);
    }

    .indicator {
        font-size: 1.5rem;
        color: var(--color-primary);
    }

    .faq-answer {
        overflow: hidden;
    }

    .inner-answer {
        padding: 0 20px 20px;
        color: var(--color-text-light);
        line-height: 1.6;
    }
</style>
