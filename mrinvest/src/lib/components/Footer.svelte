<script>
    const year = new Date().getFullYear();
</script>

<footer>
    <div class="container footer-content">
        <div class="footer-col brand">
            <h3>MIR INVEST</h3>
            <p>
                Najwyższa jakość i komfort mieszkania. Budujemy domy z pasją i
                zaangażowaniem od 20 lat.
            </p>
        </div>

        <div class="footer-col links">
            <h4>Menu</h4>
            <ul>
                <li><a href="/">Start</a></li>
                <li><a href="/aktualna-oferta">Oferta</a></li>
                <li><a href="/zrealizowane-inwestycje">Realizacje</a></li>
                <li><a href="/kontakt">Kontakt</a></li>
            </ul>
        </div>

        <div class="footer-col contact">
            <h4>Kontakt</h4>
            <p><strong>Telefon:</strong> +48 517 617 691</p>
            <p><strong>Email:</strong> biuro@mirinvest.pl</p>
            <p>Warszawa, Polska</p>
        </div>
    </div>
    <div class="footer-bottom">
        <div class="container">
            <p>&copy; {year} Mir Invest. Wszelkie prawa zastrzeżone.</p>
        </div>
    </div>
</footer>

<style>
    footer {
        background-color: var(--color-secondary);
        color: #ddd;
        padding-top: var(--spacing-lg);
    }

    .footer-content {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 40px;
        padding-bottom: var(--spacing-lg);
    }

    .footer-col h3 {
        color: var(--color-white);
        margin-bottom: 20px;
    }

    .footer-col h4 {
        color: var(--color-primary);
        font-size: 1.1rem;
        margin-bottom: 20px;
        font-family: var(--font-body);
        text-transform: uppercase;
        letter-spacing: 1px;
    }

    .footer-col p {
        margin-bottom: 10px;
        color: #bbb;
    }

    .footer-col ul {
        list-style: none;
    }

    .footer-col ul li {
        margin-bottom: 10px;
    }

    .footer-col ul li a:hover {
        color: var(--color-primary);
    }

    .footer-bottom {
        background-color: #000;
        padding: 20px 0;
        text-align: center;
        font-size: 0.9rem;
        color: #777;
    }
</style>
