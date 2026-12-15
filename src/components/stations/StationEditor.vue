<template>
  <v-sheet align="center">
    <APIStatus />
    <v-dialog v-model="showDialog" width="auto">
      <v-card>
        <v-card-text>{{ errorMessage }}</v-card-text>
        <v-card-actions>
          <v-btn color="primary" block @click="showDialog = false">Close</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
    <v-card-title v-if="!readonly">{{ route.params.id ? 'Edit' : 'Create new' }} station</v-card-title>
    <v-card-title v-else>View station</v-card-title>
    <v-card v-if="station" max-width="1200px">
      <v-form ref="stationForm" v-model="formValid" align="left">
        <v-container class="pa-5">
          <v-text-field label="Station name" v-model="station.properties.name" :rules="[rules.validName]"
            :readonly="readonly || route.params.id.length > 0" hint="Enter name of station" persistent-hint
            variant="outlined" class="my-5">
          </v-text-field>
          <v-text-field label="WIGOS station identifier" v-model="station.properties.wigos_station_identifier"
            :rules="[rules.validWSI]" :readonly="readonly || route.params.id.length > 0"
            hint="Enter the WIGOS station identifier" persistent-hint variant="outlined" class="my-5">
          </v-text-field>
          <v-text-field label="Traditional station identifier"
            v-model="station.properties.traditional_station_identifier" :readonly="readonly"
            hint="Traditional (5 or 7 digit) station identifier (required for FM-12 to BUFR conversion)" persistent-hint
            variant="outlined" class="my-5">
          </v-text-field>
          <CodeListSelector :readonly="readonly" codeList="facilityType" label="Facility type"
          defaultHint="Select facility type" v-model="station.properties.facility_type" class="my-5" :rules="[rules.facilityTypeAvailable]" />
          <v-container v-if="hasGeometry">
            <v-row>
              <v-col cols="4">
                <v-row>
                  <v-text-field label="Longitude (decimal degrees E), -180 to 180" v-model="station.geometry.longitude"
                    :rules="[rules.validLongitude]" type="number" hint="Enter the station longitude (degrees E)"
                    persistent-hint />
                </v-row>
                <v-row>
                  <v-text-field label="Latitude (decimal degrees N), -90 to 90" v-model="station.geometry.latitude"
                    :rules="[rules.validLatitude]" type="number" hint="Enter the station latitude (degrees N)"
                    persistent-hint />
                </v-row>
                <v-row>
                  <v-text-field label="Station elevation above sea level (metres)" v-model="station.geometry.elevation"
                    :rules="[rules.validElevation]" type="number" hint="Station elevation above sea level (metres)"
                    persistent-hint />
                </v-row>
              </v-col>
              <v-col cols="8">
                <LocatorMap :longitude="parseFloat(station.geometry.longitude)"
                :latitude="parseFloat(station.geometry.latitude)" />
              </v-col>
            </v-row>
          </v-container>
          <v-text-field v-if="isLandStation" label="Barometer height above sea level" v-model="station.properties.barometer_height"
          :rules="[rules.validBarometerHeight]" hint="Enter barometer height (metres)" persistent-hint type="number">
          </v-text-field>
          <v-card-item></v-card-item>
            <CodeListSelector :readonly="readonly" codeList="WMORegion" label="WMO Region" defaultHint="Select WMO region"
              v-model="station.properties.wmo_region" :rules="[rules.wmoRegionAvailable]" />
            <CodeListSelector :readonly="readonly" codeList="territory"
              label="Territory or WMO member operating the station" defaultHint="Select territory"
              v-model="station.properties.territory_name" :rules="[rules.territoryAvailable]" />
            <CodeListSelector :readonly="readonly" codeList="operatingStatus" label="Operating status"
              defaultHint="Select operating status" v-model="station.properties.status" :rules="[rules.operatingStatusAvailable]" />
            <DatasetSelector v-model="station.properties.datasets" :legacy-topics="station.properties.topics"
              multiple :readonly="readonly" :rules="[rules.dataset]" class="mt-2" />
            <v-divider />
            <v-text-field v-if="!readonly" :rules="[rules.token]" autocomplete="one-time-code" clearable v-model="token"
              label='wis2box auth token for "collections/stations"'
              :append-icon="showToken ? 'mdi-eye' : 'mdi-eye-off'" 
              :type="showToken ? 'text' : 'password'" @click:append="showToken = !showToken"
              hint='Enter wis2box auth token for "collections/stations"' persistent-token variant="outlined"
              class="my-5"></v-text-field>
            <v-card-actions v-if="!readonly">
              <v-btn @click="saveStation()" elevation=2>Save</v-btn>
              <v-btn @click="cancelEdit()" elevation=2>Cancel</v-btn>
            </v-card-actions>
            <v-card-actions v-else>
              <v-btn @click="router.push('/station/' + route.params.id + '?action=edit')" elevation=2>Edit</v-btn>
            </v-card-actions>
        </v-container>
      </v-form>
    </v-card>
  </v-sheet>
</template>
<script>
import { defineComponent, ref, watch, onBeforeMount, onMounted } from 'vue';
import { VCard, VTextField, VContainer, VRow, VBtn, VCardActions, VForm } from 'vuetify/lib/components/index.mjs';
import DatasetSelector from '@/components/stations/DatasetSelector.vue';
import LocatorMap from '@/components/LocatorMap.vue';
import { useRoute, useRouter } from 'vue-router';
import CodeListSelector from '@/components/CodeListSelector.vue';
import APIStatus from '@/components/APIStatus.vue';

function stripHTMLTags(input) {
  if (input == null) {
    return null;
  }
  if (typeof input !== 'string') {
    console.warn("Invalid input passed to stripHTMLTags, empty string returned")
    return '';
  }
  const tag_regex = /<\/?[a-zA-Z]+\/?>/g;
  const escapes = /[\x00-\x1F\x7F;\\]/g;
  return input.replace(tag_regex, '').replace(escapes, '');
}

export default defineComponent({
  name: 'StationEditor',
  components: {
    VContainer, VRow, VCard, VTextField, APIStatus,
    DatasetSelector, VBtn, VCardActions, LocatorMap, VForm, CodeListSelector
  },
  setup() {
    // Reactive variables
    const route = useRoute();
    const router = useRouter();
    const station = ref(null);
    const showDialog = ref(false);
    const errorMessage = ref(null);
    const readonly = ref(false);
    const msg = ref('');
    const token = ref(null);
    const formValid = ref(null);
    const hasGeometry = ref(null);
    const isLandStation = ref(null);
    const selectedDataset = ref(null);
    const stationForm = ref(null);
    const showToken = ref(false);

    // Define validation rules
    const facilityTypeOptions = ref(null);
    const territoryOptions = ref(null);
    const WMORegionOptions = ref(null);
    const operatingStatusOptions = ref(null);
    const rules = ref({
      validWSI: value => /^0-[0-9]{1,5}-[0-9]{0,5}-[0-9a-zA-Z]{1,16}$/.test(value) || 'Invalid WSI',
      validTSI: value => value && /^[0-9]{1,5}$/.test(value) && value.length > 0 ? true : 'TSI must be set',
      validLongitude: value => (value && isNumber(value) && !(Math.abs(value) > 180 || isNaN(value))) || hasGeometry.value === false ? true : 'Invalid longitude',
      validLatitude: value => (value && isNumber(value) && !(Math.abs(value) > 90 || isNaN(value))) || hasGeometry.value === false ? true : 'Invalid latitude',
      validElevation: value => (value && isNumber(value) && !isNaN(value))  || hasGeometry.value === false ? true : 'Invalid elevation',
      validBarometerHeight: value => (value && isNumber(value) && !isNaN(value)) || !isLandStation.value ? true : 'Invalid barometer height',
      validName: value => value && isAscii(value) && value.length > 0 ? true : 'Name must be set',
      token: value => value && value.length > 0 ? true : 'Please enter the authorization token',
      dataset: value => value && value.length > 0 ? true : 'Select at least one dataset',
      facilityTypeAvailable: () => (facilityTypeOptions.value && facilityTypeOptions.value.length > 0) || 'Facility type list unavailable',
      territoryAvailable: () => (territoryOptions.value && territoryOptions.value.length > 0) || 'Territory list unavailable',
      wmoRegionAvailable: () => (WMORegionOptions.value && WMORegionOptions.value.length > 0) || 'WMO Region list unavailable',
      operatingStatusAvailable: () => (operatingStatusOptions.value && operatingStatusOptions.value.length > 0) || 'Operating status list unavailable'
    });

    // Load code lists on mount
    onBeforeMount(async () => {
      territoryOptions.value = await loadCodeList('territory');
      facilityTypeOptions.value = await loadCodeList('facilityType');
      operatingStatusOptions.value = await loadCodeList('operatingStatus');
      WMORegionOptions.value = await loadCodeList('WMORegion');
    });

    // Helper to load code lists
    const loadCodeList = async (codeList) => {
      let data;
      try {
        const clist = await fetch(`${import.meta.env.VITE_BASE_URL}/codelists/${codeList}.json`);
        if (clist.ok) {
          await clist.json().then((d) => data = d);
        } else {
          errorMessage.value = "HTTP error fetching code list, please see console.";
          console.log(clist);
        }
      } catch (error) {
        errorMessage.value = "HTTP error fetching code list, please see console.";
        console.log(error);
      }
      return data && data['@graph'] ? data['@graph'].filter(item => item['@type'] === "skos:Concept") : [];
    };

    // Methods
    
    function isNumber(str) {
      return /^-?(\d+)?(\.\d+)?$/.test(str);
    };

    function isAscii(str) {
      return !/[^\x00-\x7f]/.test(str);
    };


    const cancelEdit = async () => {
      readonly.value = true;
      if (route.params.id) {
        loadStation(route.params.id);
        router.push('/station/' + route.params.id);
      } else {
        router.push('/station');
      }
    };

    const saveStation = async () => {
      const { valid } = await stationForm.value.validate();
      if (!valid || valid === null) {
        errorMessage.value = "Please correct the highlighted fields before submitting.";
        showDialog.value = true;
        return;
      }
      let record = {
        id: stripHTMLTags(station.value.properties.wigos_station_identifier),  // WSI
        type: 'Feature',
        properties: {
          name: stripHTMLTags(station.value.properties.name),
          wigos_station_identifier: stripHTMLTags(station.value.properties.wigos_station_identifier),  // WSI
          traditional_station_identifier: stripHTMLTags(station.value.properties.traditional_station_identifier),
          facility_type: station.value.properties.facility_type['skos:notation'] ?? null,
          territory_name: station.value.properties.territory_name['skos:notation'] ?? null,
          barometer_height: parseFloat(station.value.properties.barometer_height),
          wmo_region: station.value.properties.wmo_region['skos:notation'] ?? null,
          url: "https://oscar.wmo.int/surface/#/search/station/stationReportDetails/" +
            stripHTMLTags(station.value.properties.wigos_station_identifier),
          datasets: station.value.properties.datasets,
          status: station.value.properties.status['skos:notation'] ?? null,
          id: stripHTMLTags(station.value.properties.wigos_station_identifier)  // WSI
        }
      }

      // if facility_type is contains the string Fixed add geometry to record
      if (station.value.properties.facility_type['skos:notation'] &&
        station.value.properties.facility_type['skos:notation'].includes('Fixed')) {
        record.geometry = {
          type: 'Point',
          coordinates: [parseFloat(station.value.geometry.longitude),
          parseFloat(station.value.geometry.latitude),
          parseFloat(station.value.geometry.elevation)]
        }
      }
      else {
        record.geometry = null;
      }

      let apiURL = `${import.meta.env.VITE_API_URL}/collections/stations/items`;
      let leaf = route.params.id ? "/" + route.params.id : "";
      apiURL = apiURL + leaf;
      const response = await fetch(apiURL, {
        method: route.params.id ? 'PUT' : 'POST',
        headers: {
          'encode': 'json',
          'Content-Type': 'application/geo+json',
          'authorization': 'Bearer ' + token.value
        },
        body: JSON.stringify(record)
      });
      if (!response.ok) {
        if (response.status == 401) {
          errorMessage.value = "Unauthorized, please provide a valid 'collections/stations' token"
        }
        else if (response.status == 404) {
          errorMessage.value = "Error submitting record, API not found"
        }
        else if (response.status == 500) {
          errorMessage.value = "Error submitting record, internal server error"
        }
        else {
          errorMessage.value = "Error submitting record, please check the console";
          console.error('HTTP error', response.status);
        }
        showDialog.value = true;
      } else {
        errorMessage.value = "Station successfully submitted, redirecting to station list.";
        showDialog.value = true;
        setTimeout(() => { router.push("/station") }, 3000); // short pause to give backend time to catch up.
      }
    };

    // Mounted methods
    onBeforeMount(async () => {
      if (route.query.action === "edit") {
        readonly.value = false;
      } else {
        readonly.value = true;
      }
    });


    onMounted(async () => {
      // load codes lists
      if (route.params.id) {
        await loadStation(route.params.id);
      }
      if (!station.value) {
        readonly.value = false;
        station.value = {
          id: null,  // WSI
          type: 'Feature',
          geometry: {
            type: 'Point',
            coordinates: [null, null, null]
          },
          properties: {
            name: null,
            wigos_station_identifier: null,  // WSI
            traditional_station_identifier: null,
            facility_type: null,
            territory_name: null,
            barometer_height: null,
            wmo_region: null,
            url: null,
            topics: [],
            datasets: [],
            status: null,
            id: null  // WSI
          }
        };
      }
    })

    // load station
    const loadStation = async (wsi) => {
      const apiURL = `${import.meta.env.VITE_API_URL}/collections/stations/items/${wsi}`;
      try {
        const response = await fetch(apiURL);
        if (!response.ok && response.status !== 404) {
          throw new Error(`HTTP error! Status: ${response.status}`);
        } else if (response.status === 404) {
          errorMessage.value = "Station not found, please check the ID or register a new station."
          showDialog.value = true;
          router.push('/station/');
        } else {
          let data = await response.json();
          station.value = {
            id: data.id,  // WSI
            type: data.type,
            properties: {
              name: data.properties.name,
              wigos_station_identifier: data.properties.wigos_station_identifier,  // WSI
              traditional_station_identifier: data.properties.traditional_station_identifier,
              facility_type: data.properties.facility_type,
              territory_name: data.properties.territory_name,
              barometer_height: data.properties.barometer_height,
              wmo_region: data.properties.wmo_region,
              url: data.properties.url,
              topics: data.properties.topics || [],
              datasets: data.properties.datasets || [],
              status: data.properties.status,
              id: data.properties.id  // WSI
            }
          };
          // if geometry is not null, set geometry
          if (data.geometry) {
            station.value.geometry = {
              type: data.geometry.type,
              coordinates: data.geometry.coordinates,
              longitude: data.geometry.coordinates[0],
              latitude: data.geometry.coordinates[1],
              elevation: data.geometry.coordinates[2]
            };
          } else {
            station.value.geometry = {
              type: 'Point',
              coordinates: [null, null, null],
              longitude: null,
              latitude: null,
              elevation: null
            };
          };
        }
      }
      catch (error) {
        errorMessage.value = "Error fetching station details, please check the API end point." +
          " See logs for more information.";
        console.error("Error fetching station details:", error)
      }
    }

    // Watchers
    watch((route), () => {
      if (route.query.action === "edit") {
        readonly.value = false;
      } else {
        readonly.value = true;
      }
    })

    watch(() => station.value?.properties?.facility_type, (newValue) => {
      let facilityType = newValue?.['skos:notation'] || null;
      // check if facilityType ends with 'Fixed'
      if (facilityType && facilityType.endsWith('Fixed')) {
        hasGeometry.value = true;
        if (facilityType.includes('landFixed')) {
          isLandStation.value = true;
        } else {
          isLandStation.value = false;
        }
      } else {
        hasGeometry.value = false;
        isLandStation.value = false;
      }
    })

    return {
      station,
      saveStation,
      showDialog,
      msg,
      rules,
      route,
      router,
      readonly,
      errorMessage,
      token,
      formValid,
      stationForm,
      showToken,
      cancelEdit,
      hasGeometry,
      isLandStation,
      selectedDataset
    };
  }
});
</script>
