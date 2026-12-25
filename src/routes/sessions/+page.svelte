<script>
    import { base } from '$app/paths';
</script>

<svelte:head>
    <title>Private Sessions · Ezee Sounds</title>
    <meta name="description" content="1-to-1 and private group sound sessions from Ezee Sounds. Your time. Your space. Your sound.">
</svelte:head>

<article class="split">
    <div class="split-title">
        <h1 class="page-title">Private Sessions</h1>
        <a class="back" href="{base}/">View all pages</a>
    </div>
    <div class="split-copy">
        <p class="kicker">1-1 &amp; Private group sessions</p>
        <div class="gallery">
            <img src="{base}/sessions-2.jpg" alt="Crystal singing bowls laid out on a studio floor in front of tall windows.">
            <img src="{base}/sessions-1.jpg" alt="A private sound session in a gallery, with one person lying down and another playing bowls.">
            <video controls playsinline preload="metadata" poster="{base}/sessions-1.jpg">
                <source src="{base}/sessions.mp4" type="video/mp4">
            </video>
        </div>
        <h2>Your time. Your space. Your sound.</h2>
        <p>Whether you’re looking for a personal reset or a meaningful experience to share, our private sound sessions offer a more intimate way to experience Ezee Sounds.</p>
        <p>Designed around you, our 1-to-1 and private group sessions create space to step away from the everyday, settle into the moment and experience sound in a way that feels personal, immersive and restorative.</p>
        <p>Perfect for individuals, friends, celebrations, intimate gatherings or simply making time for yourself.</p>
        <p>No two experiences need to be the same.</p>
        <p><a class="btn" href="{base}/contact/?interest=private">Enquire about a private session</a></p>
    </div>
</article>
