<script>
    import { onMount } from 'svelte';
    import { base } from '$app/paths';

    let loopVideo;

    onMount(() => {
        const video = loopVideo;
        if (!video) return;

        const start = () => {
            video.muted = true;
            video.defaultMuted = true;
            video.playsInline = true;
            video.setAttribute('playsinline', '');
            video.setAttribute('webkit-playsinline', '');
            const attempt = video.play();
            if (attempt !== undefined) {
                attempt.catch(() => {});
            }
        };

        const resumeIfVisible = () => {
            if (!document.hidden) start();
        };

        start();
        video.addEventListener('loadedmetadata', start);
        video.addEventListener('canplay', start);
        document.addEventListener('visibilitychange', resumeIfVisible);
        window.addEventListener('pageshow', start);
        window.addEventListener('touchstart', start, { passive: true });
        window.addEventListener('click', start);

        return () => {
            video.removeEventListener('loadedmetadata', start);
            video.removeEventListener('canplay', start);
            document.removeEventListener('visibilitychange', resumeIfVisible);
            window.removeEventListener('pageshow', start);
            window.removeEventListener('touchstart', start);
            window.removeEventListener('click', start);
        };
    });
</script>

<svelte:head>
    <title>Ezee Sounds · Sound. Stillness. Something different.</title>
    <meta name="description" content="Ezee Sounds is a duo bringing a restorative hybrid sound-bath journey. Traditional sound healing, electronic bass and guided meditation.">
</svelte:head>

<section class="loop">
    <video
        bind:this={loopVideo}
        class="loop-video"
        src="{base}/home-loop.mp4"
        autoplay
        muted
        loop
        playsinline
        webkit-playsinline
        preload="auto"
        disablepictureinpicture
        poster="{base}/home-poster.jpg"
        aria-hidden="true"
    ></video>
    <div class="loop-shade" aria-hidden="true"></div>
    <div class="loop-copy">
        <h1>
            <span>Sound. Stillness.</span>
            <span>Something different.</span>
        </h1>
        <p class="lede">Ezee Sounds is a duo bringing a restorative hybrid sound-bath journey designed to calm the nervous system and create space for reflection, rest and creative reset.</p>
    </div>
</section>

<section class="intro">
    <p>A different kind of sound.</p>
    <p>We blend traditional sound healing with electronic bass &amp; guided meditation to create an immersive experience.</p>
    <p>From intimate 1-to-1 sessions to private gatherings, corporate wellness and curated events, we bring a fresh perspective to sound-led wellbeing.</p>
    <p>No pressure, no pretence — just a grounding moment to pause and take it ezee.</p>
    <div class="actions">
        <a class="btn" href="{base}/sessions/">Book a session</a>
        <a class="btn btn-quiet" href="https://linktr.ee/ezeesounds" rel="noopener">Explore upcoming events</a>
    </div>
</section>

<nav class="topics" aria-label="Explore Ezee Sounds">
    <a href="{base}/story/">Our Story</a>
    <a href="{base}/sessions/">Private Sessions</a>
    <a href="{base}/events/">Public Events</a>
    <a href="{base}/corporate/">Corporate Wellness</a>
    <a href="{base}/collaborations/">Collaborations</a>
    <a href="{base}/contact/">Contact</a>
</nav>
