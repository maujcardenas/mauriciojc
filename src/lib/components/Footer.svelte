<footer>
    <div class="footer-container">
        <div class="footer-col">
            <h3>Mauriciojc</h3>
            <div class="footer-menu">
                <p>Blog personal.</p>
                <p>
                    Website desarrollado por mi con tecnología Svelte, puedes
                    ver mis servicios web en:
                </p>
                <a href="/des-web">Desarrollo Web</a>
            </div>
        </div>
        <div class="footer-col">
            <h3>Menú Completo</h3>
            <div class="footer-menu">
                <a href="/">Inicio</a>
                <a href="/blog">Blog</a>
                <a href="/blog/meditacion">Meditación</a>
                <a href="/blog/recomendaciones">Recomendaciones</a>
                <a href="/blog/foto">Fotografía</a>
                <a href="/des-web">Desarrollo Web</a>
                <a href="hptts://mautematicas.com">Mautematicas</a>
                <a href="/#contact">Contacto</a>
            </div>
        </div>
        <div class="footer-col">
            <h3>Contacto y Redes</h3>
            <div class="footer-menu">
                <a href="mailto:mau@mauriciojc.com">mau@mauriciojc.com</a>
                <a href="https://wa.me/593984029541">WhatsApp</a>
                <a href="https://linkedin.com/in/mauriciojc">LinkedIn</a>
                <a href="https://youtube.com/@mautematicas">YouTube</a>
            </div>
        </div>
    </div>
</footer>

<style>
    footer {
        width: 100%;
        background-color: #104239;
        z-index: 1000;
        color: #fff;
    }
    .footer-container {
        max-width: 1200px;
        margin: 0 auto;
        display: flex;
        flex-direction: row;
        justify-content: space-between;
        flex-wrap: wrap;
        gap: 2rem;
        padding: 2.4rem;
    }

    .footer-col {
        display: flex;
        flex-direction: column;
        gap: 0.4rem;
        flex: 1 1 0;
        padding: 0rem 2rem;
    }

    .footer-menu {
        display: flex;
        flex-direction: column;
        justify-content: flex-start;
        gap: 0.2rem;
    }
    a {
        text-decoration: underline;
    }
    a:hover {
        color: #c7edf9;
    }
</style>
