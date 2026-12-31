<script setup lang="ts">
import { computed } from "vue";
import { useRoute } from "vitepress";

const BRIDGE_DOCS_PATH = "/docs/products/Bridge";
const ANNOUNCEMENT_LINK = "https://x.com/SingularityNET/status/2102221596752482469";

const route = useRoute();
const isBridgePage = computed(() => route.path.startsWith(BRIDGE_DOCS_PATH));
</script>

<template>
    <div v-if="isBridgePage" class="danger custom-block bridge-notice">
        <p class="custom-block-title">The bridge is closed</p>
        <p>
            SingularityNET deactivated its bridges after the security incident of September 19, 2026. They stay closed
            until an independent security review confirms that they are safe to restore. See the
            <a :href="ANNOUNCEMENT_LINK" target="_blank" rel="noreferrer">announcement</a>.
        </p>
        <p>Until then, please don't start a conversion, and don't trust any site or message that offers one.</p>
    </div>
</template>

<style scoped>
.bridge-notice {
    margin-bottom: 24px;
}
</style>
