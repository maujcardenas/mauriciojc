<script>
    import LinkedInLogo from "$lib/components/social-media/LinkedInLogo.svelte";
    import YouTubeLogo from "$lib/components/social-media/YouTubeLogo.svelte";
    import WhatsAppLogo from "$lib/components/social-media/WhatsAppLogo.svelte";
</script>

<header>
    <div class="header-container">
        <div class="header-part-1">
            <div class="logo-section">
                <a href="/" class="website-name-link">mauriciojc.com </a>
            </div>

            <div class="social-icons">
                <a
                    href="https://www.linkedin.com/in/mauriciojc/"
                    aria-label="LinkedIn"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    <LinkedInLogo />
                </a>
                <a
                    href="https://www.youtube.com/@mautematicas"
                    aria-label="YouTube"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    <YouTubeLogo />
                </a>
                <a
                    href="https://wa.me/593984029541"
                    aria-label="WhatsApp"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    <WhatsAppLogo />
                </a>
            </div>
        </div>

        <div class="header-part-2">
            <nav class="nav-menu">
                <a class="nav-item" href="/">Inicio</a>
                <a class="nav-item" href="/blog">Blog</a>
                <a class="nav-item" href="/blog/meditacion">Meditación</a>
                <a class="nav-item" href="/blog/recomendaciones"
                    >Recomendaciones</a
                >
                <a class="nav-item" href="/blog/foto">Fotografía</a>
                <a class="nav-item" href="/#contacto">Contacto</a>
            </nav>
        </div>
    </div>
</header>

<style>
    header {
        position: sticky;
        top: 0;
        left: 0;
        width: 100%;
        background-color: #104239;
        z-index: 1000;
        color: #fff;
    }

    .header-container {
        max-width: 1200px;
        margin: 0 auto;
        display: flex;
        flex-direction: column;
        gap: 0.8rem;
        /* padding: 0.8rem 1.6rem; */
        /* justify-content: space-between; */
        /* align-items: center; */
        /* flex-wrap: wrap; */
    }

    .header-part-1 {
        display: flex;
        flex-direction: row;
        justify-content: space-between;
        padding: 0.8rem;
    }
    .header-part-2 {
        padding: 0.8rem;
    }

    .website-name-link {
        display: inline-block;
    }

    .social-icons {
        display: flex;
        align-items: center;
        gap: 0.4rem;
    }

    .nav-menu {
        display: flex;
        flex-direction: row;
        flex-wrap: wrap;
        justify-content: flex-start;
        align-items: center;
        gap: 0rem;
    }
    .nav-item {
        padding: 0.4rem 0rem 0.4rem 0.4rem;
    }
</style>
