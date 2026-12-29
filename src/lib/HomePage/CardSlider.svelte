<script lang="ts">
	export let orgs: any[] = [];

	// Show the logos three times over; the strip scrolls by one full set and
	// then restarts, so the loop is seamless for any number of partners.
	const count = orgs.length;
	orgs = [...orgs, ...orgs, ...orgs];
</script>

<div class="slider" style="--count: {count}">
	<div class="slide-track">
		{#each orgs as org}
			<button class="slide" on:click={() => window.open(org['link'], '_blank')}>
				<img src={org['image']} height="100" width="250" alt={'logo'} />
			</button>
		{/each}
	</div>
</div>

<style lang="scss">
	@mixin white-gradient {
		background: linear-gradient(to right, rgba(255, 255, 255, 1) 0%, rgba(255, 255, 255, 0) 100%);
		height: 150px;
	}

	// One slide's footprint: its width plus left and right margins.
	$slideStep: calc(150px + 3rem);

	// Animation
	@keyframes scroll {
		0% {
			transform: translateX(0);
		}
		100% {
			transform: translateX(calc(-1 * #{$slideStep} * var(--count)));
		}
	}

	// Styling
	.slider {
		background-color: white;
		box-shadow: 0 10px 20px -5px rgba(0, 0, 0, 0.125);
		margin: auto;
		overflow: hidden;
		position: relative;
		height: 150px;
		width: 80%;
		margin-top: 3rem;
		border-radius: 2rem;

		&::before,
		&::after {
			@include white-gradient;
			content: '';
			height: 200px;
			position: absolute;
			width: 200px;
			z-index: 2;
		}

		&::after {
			right: 0;
			top: 0;
			transform: rotateZ(180deg);
		}

		&::before {
			left: 0;
			top: 0;
		}

		.slide-track {
			animation: scroll calc(3.4s * var(--count)) linear infinite; // same pace as before
			display: flex;
			width: calc(#{$slideStep} * var(--count) * 3);
		}

		.slide {
			flex-shrink: 0;
			height: 150px;
			width: 150px;
			margin: 0rem 1.5rem;
			img {
				width: 100%;
				height: 100%;
				object-fit: contain;
			}
		}
	}
</style>
