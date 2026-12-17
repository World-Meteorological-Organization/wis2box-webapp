<template>
  <v-select :items="items" item-title="id" item-value="id" :label="label"
    v-model="selected" :readonly="readonly" :rules="rules" :loading="loading"
    :error-messages="errorMessage" :hint="hint" persistent-hint :multiple="multiple"
    variant="outlined" />
</template>

<script>
import { defineComponent, ref, computed, onBeforeMount, watch } from 'vue';
import { VSelect } from 'vuetify/lib/components/index.mjs';

export default defineComponent({
  name: 'DatasetSelector',
  components: { VSelect },
  props: {
    modelValue: {},
    legacyTopics: {
      type: Array,
      default: () => []
    },
    readonly: {
      type: Boolean,
      default: false
    },
    multiple: {
      type: Boolean,
      default: false
    },
    rules: {
      type: Array
    }
  },
  emits: ['update:modelValue'],
  setup(props, { emit }) {
    const options = ref(null);
    const errorMessage = ref(null);
    const loading = ref(true);
    const unmatchedTopics = ref([]);
    let migrationAttempted = false;

    const selected = computed({
      get: () => props.modelValue,
      set: value => emit('update:modelValue', value)
    });
    const label = computed(() => props.multiple ? 'Datasets' : 'Dataset');
    const hint = computed(() => unmatchedTopics.value.length
      ? 'Some station topics have no matching datasets. Review the selection.' : 'Select dataset');
    const items = computed(() => {
      const available = options.value || [];
      const current = props.multiple ? (props.modelValue || []) : [props.modelValue];
      const missing = current.filter(id => id && !available.some(option => option.id === id));
      return [...available, ...missing.map(id => ({ id }))];
    });

    watch(() => props.legacyTopics, () => {
      migrationAttempted = false;
      unmatchedTopics.value = [];
    }, { flush: 'sync' });

    watch([() => props.legacyTopics, options], ([topics, datasets]) => {
      if (migrationAttempted || !datasets || !topics.length) return;
      migrationAttempted = true;
      if (props.modelValue?.length) return;
      unmatchedTopics.value = topics.filter(topic => !datasets.some(dataset => dataset.topic === topic));
      const matches = datasets.filter(dataset => topics.includes(dataset.topic)).map(dataset => dataset.id);
      if (matches.length) emit('update:modelValue', matches);
    }, { immediate: true });

    onBeforeMount(async () => {
      try {
        if (import.meta.env.VITE_TEST_MODE === 'true' || import.meta.env.VITE_API_URL == undefined) {
          options.value = [
            { id: 'urn:wmo:md:test:dataset1', topic: 'origin/a/wis2/test1-centre/core/test1' },
            { id: 'urn:wmo:md:test:dataset2', topic: 'origin/a/wis2/test2-centre/core/test2' }
          ];
        } else {
          const apiUrl = `${import.meta.env.VITE_API_URL}/collections/discovery-metadata/items?f=json`;
          let nextUrl = new URL(apiUrl, window.location.href).href;
          const visited = new Set();
          const datasets = [];
          while (nextUrl) {
            if (visited.has(nextUrl)) throw new Error('Repeated discovery metadata page');
            visited.add(nextUrl);
            const response = await fetch(nextUrl);
            if (!response.ok) throw new Error(`HTTP error! Status: ${response.status}`);
            const data = await response.json();
            if (!Array.isArray(data.features)) throw new Error('Invalid discovery metadata response');
            datasets.push(...data.features.filter(feature => feature.id).map(feature => ({
              id: feature.id,
              topic: feature.properties?.['wmo:topicHierarchy']
            })));
            const next = data.links?.find(link => link.rel === 'next');
            nextUrl = next?.href ? new URL(next.href, nextUrl).href : null;
          }
          options.value = datasets.sort((first, second) => first.id.localeCompare(second.id, undefined, { sensitivity: 'base' }));
        }
      } catch (error) {
        errorMessage.value = 'Error fetching dataset identifiers, please check the API end point.';
        console.error('Error fetching dataset identifiers:', error);
      } finally {
        loading.value = false;
      }
    });

    return { selected, label, hint, items, loading, errorMessage };
  }
});
</script>