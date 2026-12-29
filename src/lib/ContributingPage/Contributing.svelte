<script lang="ts">
	// Helpers
	import snarkdown from 'snarkdown';
	// Data
	import ContributingPageMD from '../../data/ContributingPage.md?raw';
</script>

<div class="md-container">
	<!-- Contributing page markdown -->
	{@html snarkdown(ContributingPageMD)}
</div>

<style lang="scss">
	.md-container h1 {
		margin-top: 0;
	}
</style>
