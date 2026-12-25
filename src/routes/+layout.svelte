<script>
    import { base } from '$app/paths';
    import { page } from '$app/state';

    let { children } = $props();
    let menuOpen = $state(false);
    let sessionsOpen = $state(false);

    const sessionLinks = [
        { href: `${base}/sessions/`, label: 'Private Sessions' },
        { href: `${base}/events/`, label: 'Public Events' },
        { href: `${base}/corporate/`, label: 'Corporate Wellness' },
        { href: `${base}/collaborations/`, label: 'Collaborations' }
    ];

    function current(href) {
        return page.url.pathname === href || page.url.pathname === href.replace(/\/$/, '');
    }

    function sessionsCurrent() {
        return sessionLinks.some((link) => current(link.href));
    }

    function closeMenus() {
        menuOpen = false;
        sessionsOpen = false;
    }
</script>

<svelte:head>
    <link rel="icon" href="{base}/favicon.svg" type="image/svg+xml">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
    <link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@600;700;800&family=Outfit:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="{base}/ezee.css">
</svelte:head>

<a class="skip" href="#main">Skip to content</a>

<header class="mast">
    <a class="brand" href="{base}/" aria-label="Ezee Sounds home">
        <img src="{base}/logo.jpg" alt="Ezee Sounds">
    </a>
    <button
        class="menu-toggle"
        type="button"
        aria-expanded={menuOpen}
        aria-controls="site-menu"
        aria-label={menuOpen ? 'Close menu' : 'Open menu'}
        onclick={() => (menuOpen = !menuOpen)}
    >
        <span></span>
        <span></span>
        <span></span>
    </button>
    <nav id="site-menu" class="nav" class:open={menuOpen} aria-label="Ezee Sounds">
        <a
            href="{base}/"
            aria-current={current(`${base}/`) ? 'page' : undefined}
            onclick={closeMenus}
        >Home</a>
        <a
            href="{base}/story/"
            aria-current={current(`${base}/story/`) ? 'page' : undefined}
            onclick={closeMenus}
        >Our Story</a>
        <div class="nav-drop" class:open={sessionsOpen}>
            <button
                class="nav-drop-toggle"
                type="button"
                aria-expanded={sessionsOpen}
                aria-controls="sessions-menu"
                aria-current={sessionsCurrent() ? 'page' : undefined}
                onclick={() => (sessionsOpen = !sessionsOpen)}
            >Sessions</button>
            <div id="sessions-menu" class="nav-drop-menu">
                {#each sessionLinks as link}
                    <a
                        href={link.href}
                        aria-current={current(link.href) ? 'page' : undefined}
                        onclick={closeMenus}
                    >{link.label}</a>
                {/each}
            </div>
        </div>
        <a
            href="{base}/contact/"
            aria-current={current(`${base}/contact/`) ? 'page' : undefined}
            onclick={closeMenus}
        >Contact</a>
    </nav>
</header>

<div id="main">
    {@render children()}
</div>

<footer class="colophon">
    <p class="foot-meta">
        <a href="https://wa.me/447999360655" rel="noopener">WhatsApp</a>
        <a href="https://www.instagram.com/ezeesounds/" rel="noopener">Instagram</a>
        <a href="mailto:Ezeesoundz@gmail.com">Email</a>
        <a href="https://linktr.ee/ezeesounds" rel="noopener">Linktree</a>
        <a href="{base}/contact/">Contact</a>
        <a href="{base}/sessions/">Private sessions</a>
        <a href="https://linktr.ee/ezeesounds" rel="noopener">Upcoming events</a>
    </p>
</footer>
