<section class="section contact-section">
    <div class="container">
        <div class="contact-wrapper">
            <div class="contact-info">
                <h3>Skontaktuj się z nami</h3>
                <p>
                    Masz pytania? Jesteśmy do Twojej dyspozycji. Zadzwoń lub
                    napisz do nas.
                </p>

                <div class="info-item">
                    <strong>Telefon</strong>
                    <p>+48 517 617 691</p>
                </div>

                <div class="info-item">
                    <strong>Email</strong>
                    <p>biuro@mirinvest.pl</p>
                </div>
            </div>

            <form class="contact-form" on:submit|preventDefault>
                <div class="form-group">
                    <label for="name">Imię i nazwisko</label>
                    <input type="text" id="name" placeholder="Jan Kowalski" />
                </div>

                <div class="form-group">
                    <label for="email">Adres e-mail</label>
                    <input
                        type="email"
                        id="email"
                        placeholder="jan@example.com"
                    />
                </div>

                <div class="form-group">
                    <label for="message">Wiadomość</label>
                    <textarea
                        id="message"
                        rows="5"
                        placeholder="Treść wiadomości..."
                    ></textarea>
                </div>

                <button type="submit" class="btn">Wyślij wiadomość</button>
            </form>
        </div>
    </div>
</section>

<style>
    .contact-section {
        background-color: var(--color-secondary);
        color: var(--color-white);
    }

    .contact-wrapper {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 60px;
    }

    .contact-info h3 {
        color: var(--color-white);
        margin-bottom: 20px;
    }

    .contact-info p {
        color: #bbb;
        margin-bottom: 30px;
    }

    .info-item {
        margin-bottom: 20px;
    }

    .info-item strong {
        display: block;
        color: var(--color-primary);
        margin-bottom: 5px;
    }

    .contact-form {
        background-color: var(--color-white);
        padding: 40px;
        border-radius: var(--radius-sm);
        color: var(--color-text);
    }

    .form-group {
        margin-bottom: 20px;
    }

    label {
        display: block;
        margin-bottom: 8px;
        font-weight: 600;
        font-size: 0.9rem;
    }

    input,
    textarea {
        width: 100%;
        padding: 12px;
        border: 1px solid #ddd;
        border-radius: 4px;
        font-family: inherit;
        font-size: 1rem;
        transition: border-color 0.3s;
    }

    input:focus,
    textarea:focus {
        outline: none;
        border-color: var(--color-primary);
    }

    @media (max-width: 768px) {
        .contact-wrapper {
            grid-template-columns: 1fr;
            gap: 40px;
        }
    }
</style>
