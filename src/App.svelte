<script>
    import Cover from './lib/Cover.svelte'
    import Map from './lib/Map.svelte';
    import SidePanel from './lib/SidePanel.svelte';

    let panelOpen = false;

    function togglePanel() {
        panelOpen = !panelOpen;
    }

    function closePanel() {
        panelOpen = false;
    }
</script>

<main>
    <Map />
    
    <button class="about-btn" on:click={togglePanel}>About</button>
    <a href="https://open.spotify.com/playlist/36mWXWbooGK3NfTFWU2Ahm?si=lndbA9j0Tq-j6FBjmycDOQ" target="_blank">
        <button class="playlist-btn">
            Get the playlist
        </button>
    </a>
    
    <SidePanel open={panelOpen} onClose={closePanel} />
    
    <Cover />
</main>

<style>
    main {
        position: relative;
        width: 100vw;
        height: 100vh;
        overflow: hidden;
    }

    .about-btn {
        position: fixed;
        z-index: 2;
        top: 1.5rem;
        left: 1.5rem;
    }

    .playlist-btn {
        position: fixed;
        z-index: 2;
        top: 1.5rem;
        right: 1.5rem;
    }
</style>