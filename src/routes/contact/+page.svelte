<script>
    import { onMount } from 'svelte';

    const interests = [
        { value: 'private', label: 'Private session' },
        { value: 'event', label: 'Public event' },
        { value: 'corporate', label: 'Corporate wellness' },
        { value: 'collaboration', label: 'Collaboration' },
        { value: 'other', label: 'Something else' }
    ];

    const instagram = 'https://www.instagram.com/ezeesounds/';
    const linktree = 'https://linktr.ee/ezeesounds';
    const emailAddress = 'Ezeesoundz@gmail.com';

    let name = $state('');
    let email = $state('');
    let interest = $state('private');
    let message = $state('');
    let sent = $state('');

    onMount(() => {
        const requested = new URLSearchParams(window.location.search).get('interest');
        if (requested && interests.some((item) => item.value === requested)) {
            interest = requested;
        }
    });

    function enquiryText() {
        const chosen = interests.find((item) => item.value === interest)?.label ?? 'Enquiry';
        return `Hi Ezee Sounds, I'm ${name}. ${chosen}. ${message} (${email})`;
    }

    function formReady(form) {
        return form.reportValidity();
    }

    function emailUs(event) {
        const form = event.currentTarget.form;
        if (!formReady(form)) return;
        const subject = 'Ezee Sounds enquiry';
        window.location.href = `mailto:${emailAddress}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(enquiryText())}`;
        sent = 'email';
    }

    function whatsappUs(event) {
        event.preventDefault();
        window.open(`https://wa.me/447999360655?text=${encodeURIComponent(enquiryText())}`, '_blank', 'noopener');
        sent = 'whatsapp';
    }
</script>

<svelte:head>
    <title>Contact · Ezee Sounds</title>
    <meta name="description" content="Contact Ezee Sounds about a private session, public event, corporate booking or collaboration.">
</svelte:head>

<article class="split">
    <div class="split-title">
        <h1 class="page-title">Contact</h1>
        <div class="socials" aria-label="Ezee Sounds links">
            <a href={instagram} rel="noopener" aria-label="Instagram">
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <rect x="3.5" y="3.5" width="17" height="17" rx="5" fill="none" stroke="currentColor" stroke-width="1.6"/>
                    <circle cx="12" cy="12" r="4" fill="none" stroke="currentColor" stroke-width="1.6"/>
                    <circle cx="17.2" cy="6.8" r="1" fill="currentColor"/>
                </svg>
            </a>
            <a href="mailto:{emailAddress}" aria-label="Email">
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <rect x="3.5" y="5.5" width="17" height="13" rx="1.5" fill="none" stroke="currentColor" stroke-width="1.6"/>
                    <path d="M4 7l8 6 8-6" fill="none" stroke="currentColor" stroke-width="1.6"/>
                </svg>
            </a>
            <span class="social-pending" aria-label="LinkedIn link coming soon" title="LinkedIn link coming soon">
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <rect x="3.5" y="3.5" width="17" height="17" rx="2" fill="none" stroke="currentColor" stroke-width="1.6"/>
                    <path d="M8 10.5V17M8 7.6v.2M11.2 17v-4.1c0-1.5.9-2.4 2.2-2.4 1.2 0 2.1.8 2.1 2.4V17" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/>
                </svg>
            </span>
            <a href={linktree} rel="noopener" aria-label="Linktree">
                <svg viewBox="0 0 24 24" aria-hidden="true">
                    <path d="M12 3.5v17M12 8.5L7 5.5M12 8.5l5-3M12 13.5L7 10.5M12 13.5l5-3" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/>
                </svg>
            </a>
        </div>
    </div>
    <div class="split-copy">
        <form class="form" onsubmit={whatsappUs}>
            <label>
                Name
                <input bind:value={name} name="name" autocomplete="name" required>
            </label>
            <label>
                Email
                <input bind:value={email} name="email" type="email" autocomplete="email" required>
            </label>
            <label>
                I’m asking about
                <select bind:value={interest} name="interest">
                    {#each interests as item}
                        <option value={item.value}>{item.label}</option>
                    {/each}
                </select>
            </label>
            <label>
                Message
                <textarea bind:value={message} name="message" required></textarea>
            </label>
            <div class="actions form-actions">
                <button class="btn" type="button" onclick={emailUs}>Email us</button>
                <button class="btn btn-quiet" type="submit">WhatsApp us</button>
            </div>
        </form>
        {#if sent === 'email'}
            <p class="thanks">Your email app should now be open with the message ready to send to {emailAddress}.</p>
        {:else if sent === 'whatsapp'}
            <p class="thanks">WhatsApp should now be open with your message. If it did not open, use 07999 360655.</p>
        {/if}
    </div>
</article>
