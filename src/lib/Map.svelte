<script>
	import { LngLat, Map, Popup, Marker } from "mapbox-gl";
	import "mapbox-gl/dist/mapbox-gl.css";
	import { onMount, onDestroy } from "svelte";

	let map;
	let mapContainer;

	let long = 77.601;
	let lat = 12.977;
	let zoom = 16.0;
	// let bearing = ;

	let initialState = { long, lat, zoom };

	// Popup
	function buildPopup(p) {
		const imgBlock = p.image
			? `<img class="mbp-image" src="${p.image}" alt="${p.image_alt ?? ""}" loading="lazy">`
			: "";

		const spotifyBlock = p.spotify_embed
			? `<div class="mbp-spotify">
                    <iframe
                    	data-testid="embed iframe"
                        src="${p.spotify_embed}"
                        width="100%"
                        height="80"
                        frameborder="0"
                        allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture"
                        loading="lazy"
                    ></iframe>
                </div>`
			: "";

		return `
            <div class="mbp-popup">
                ${imgBlock}
                <div class="mbp-body">
                    <span class="mbp-date">${p.date ?? ""}</span>
                    <!-- ${p.title ? `<h3 class="mbp-title">${p.title}</h3>` : ""} -->
                    <p class="mbp-description">${p.description ?? ""}</p>
                    ${spotifyBlock}
                </div>
            </div>
        `;
	}

	// Marker + Popup
	const markers = [];

	function addMarkers(geojson) {
		geojson.features.forEach((feature) => {
			const [lng, lat] = feature.geometry.coordinates;
			const props = feature.properties;

			// Custom Marker – Swap the inner markup and CSS with an SVG below.
			const el = document.createElement("div");
			el.className = "map-marker";
			el.setAttribute("aria-label", props.title ?? "Location");
			el.setAttribute("role", "button");
			el.setAttribute("tabindex", "0");
			const icon = document.createElement("img");
			icon.src = `${import.meta.env.BASE_URL}marker.svg`;
			icon.alt = "";
			icon.draggable = false;
			el.append(icon);

			// Popup
			const popup = new Popup({
				offset: 16, // b/w marker and popup
				maxWidth: "360px",
				closeButton: true,
				closeOnClick: false,
				focusAfterOpen: false,
			}).setHTML(buildPopup(props));

			// Marker
			const marker = new Marker({ element: el })
				.setLngLat([lng, lat])
				.setPopup(popup)
				.addTo(map);

			// Keyboard operation
			el.addEventListener("keydown", (e) => {
				if (e.key === "Enter" || e.key === "") {
					e.preventDefault();
					marker.togglePopup();
				}
			});

			markers.push(marker);
		});
	}

	onMount(() => {
		const accessToken = import.meta.env.VITE_MAPBOX_ACCESS_TOKEN;
		if (!accessToken) {
			console.error(
				"Mapbox access token is missing. Set VITE_MAPBOX_ACCESS_TOKEN in your local .env file.",
			);
			return;
		}

		map = new Map({
			container: mapContainer,
			accessToken,
			style: "mapbox://styles/dpuk/cmjcg71ks000y01qv4kthd0ae",
			center: [initialState.long, initialState.lat],
			zoom: initialState.zoom,
			bearing: -10.4,
			pitch: 42,
			maxBounds: [
				[77.11, 12.7], // southwest corner
				[78.07, 13.24], // northeast corner
			],
			minZoom: 14,
			maxZoom: 18,
		});

		map.on("load", async () => {
			try {
				const res = await fetch(`${import.meta.env.BASE_URL}locations.geojson`);
				const data = await res.json();
				addMarkers(data);
			} catch (err) {
				console.error("Failed to load locations.geojson:", err);
			}
		});

		map.on("error", (e) => {
			console.error("Mapbox error:", e?.error || e);
		});
	});

	onDestroy(() => {
		markers.forEach((m) => m.remove());
		if (map) map.remove();
	});
</script>

<div class="map" bind:this={mapContainer}></div>

<style>
	.map {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
	}

	/* Marker */
	:global(.map-marker) {
		width: 32px;
		height: 32px;
		cursor: pointer;
		transition: box-shadow 0.15s ease;
	}

	:global(.map-marker img) {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: contain;
		filter: drop-shadow(0 1px 4px rgba(0, 0, 0, 0.35));
	}

	:global(.map-marker:hover),
	:global(.map-marker:focus-visible) {
		transform: scale(1.35);
		filter: drop-shadow(0 2px 8px rgba(0, 0, 0, 0.4));
		outline: none;
	}

	/* Pop-up shell */
	:global(.mapbox-popup-content) {
		padding: 0;
		border-radius: 10px;
		overflow: hidden;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.18);
		font-family: var(--font-serif);
	}

	/* Close Button */
	:global(.mapboxgl-popup-close-button) {
		font-size: 18px;
		color: var(--text-subtle);
		line-height: 1;
		/* Layout */
		padding: 6px 10px;
		z-index: 1;
		/* Style */
		background: none;
		box-shadow: none;
	}

	:global(.mapboxgl-popup-close-button:hover) {
		cursor: pointer;
		color: var(--text-secondary);
		/* Style */
		border: none;
		background: rgba(0, 0, 0, 0.06);
		box-shadow: none;
	}

	:global(.mapboxgl-popup-close-button:active) {
		box-shadow: none;
		transform: none;
	}

	/* Popup inner layout */
	:global(.mbp-popup) {
		display: flex;
		width: 100%;
		flex-direction: column;
		align-items: flex-start;
	}

	:global(.mbp-image) {
		display: block;
		width: 100%;
		height: 152px;
		object-fit: cover;
	}

	:global(.mbp-body) {
		display: flex;
		padding: 24px;
		flex-direction: column;
		align-items: flex-start;
		gap: 16px;
		align-self: stretch;
	}

	:global(.mbp-date) {
		align-self: stretch;
		color: #586678;
		font-family: var(--font-mono);
		font-size: 14px;
		font-style: normal;
		font-weight: 400;
		line-height: normal;
	}

	:global(.mbp-title) {
		align-self: stretch;
		color: #000;
		font-family: var(--font-serif);
		font-size: 28px;
		font-style: normal;
		font-weight: 600;
		line-height: normal;
	}

	:global(.mbp-description) {
		align-self: stretch;
		color: #37414b;
		font-family: var(--font-serif);
		font-size: 18px;
		font-style: normal;
		font-weight: 400;
		line-height: normal;
	}

	:global(.mbp-spotify) {
		border-radius: 4px;
		overflow: hidden;
		align-self: stretch;
	}
</style>
