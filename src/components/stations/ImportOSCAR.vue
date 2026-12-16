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
    <v-dialog v-model="showLoading" width="auto">
      <v-card>
        <v-card-text>Searching for station record on OSCAR/Surface</v-card-text>
        <v-progress-linear indeterminate rounded height="12" color="#004f9f">
        </v-progress-linear>
      </v-card>
    </v-dialog>
    <v-card max-width="1200px">
      <v-card-title class="big-title">Add a station</v-card-title>
      <v-card-item>
        <div v-if="!station._meta.ready" class="station-options">
          <section class="station-option">
            <p class="text-subtitle-1">Import from OSCAR/Surface</p>
            <v-form @submit.prevent="submit">
              <v-row align="center" class="ma-0">
                <v-col cols="12" sm="8" class="pa-0 pr-sm-3">
                  <v-text-field :rules="[rules.validWSI]" v-model="wsi" label="WIGOS Station Identifier"
                    hint="Enter WIGOS Station Identifier" persistent-hint @blur="trimWSI" @keyup.enter="submit" />
                </v-col>
                <v-col cols="12" sm="4" class="pa-0">
                  <v-btn block height="56" color="success" variant="flat" class="station-action" @click="submit">
                    Search
                  </v-btn>
                </v-col>
              </v-row>
            </v-form>
          </section>
          <div class="station-option-divider"><span>OR</span></div>
          <section class="station-option station-manual-option">
            <p class="text-subtitle-1">Manual entry</p>
            <v-btn height="56" color="primary" variant="flat" class="station-action"
              @click="goToManualEntry">
              Provide station data
            </v-btn>
          </section>
        </div>
      </v-card-item>
    </v-card>
    <v-card v-if="station && station._meta.ready" max-width="1200px">
      <v-form ref="stationForm" v-model="formValid" align="left">
        <v-card-item>
          <v-text-field label="Station name" v-model="station.properties.name" readonly :rules="[rules.validName]"
            hint="Enter name of station" persistent-hint>
          </v-text-field>
        </v-card-item>
        <v-card-item>
          <v-text-field label="WIGOS station identifier" v-model="station.properties.wigos_station_identifier" readonly
            :rules="[rules.validWSI]" hint="Enter the WIGOS station identifier" persistent-hint>
          </v-text-field>
        </v-card-item>
        <v-card-item>
          <v-text-field label="Traditional station identifier"
            v-model="station.properties.traditional_station_identifier"
            hint="Traditional (5 or 7 digit) station identifier (required for FM-12 to BUFR conversion)" persistent-hint>
          </v-text-field>
        </v-card-item>
        <v-card-item>
          <CodeListSelector codeList="facilityType" label="Facility type" defaultHint="Select facility type"
            v-model="station.properties.facility_type" :rules="[rules.facilityTypeAvailable]" />
        </v-card-item>
        <v-card-item v-if="hasGeometry">
          <v-container>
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
        </v-card-item>
        <v-card-item v-if="isLandStation">
          <v-text-field label="Barometer height above sea level" v-model="station.properties.barometer_height"
            :rules="[rules.validBarometerHeight]" hint="Enter barometer height (metres)" persistent-hint type="number">
          </v-text-field>
        </v-card-item>
        <v-card-item>
          <CodeListSelector codeList="WMORegion" label="WMO Region" defaultHint="Select WMO region"
            v-model="station.properties.wmo_region" :rules="[rules.wmoRegionAvailable]" />
        </v-card-item>
        <v-card-item>
          <CodeListSelector codeList="territory" label="Territory or WMO member operating the station"
            defaultHint="Select territory" v-model="station.properties.territory_name" :rules="[rules.territoryAvailable]" />
        </v-card-item>
        <v-card-item>
          <CodeListSelector codeList="operatingStatus" label="Operating status" defaultHint="Select operating status"
            v-model="station.properties.status" :rules="[rules.operatingStatusAvailable]" />
        </v-card-item>
        <v-card-item>
          <DatasetSelector v-model="station.properties.datasets" multiple :rules="[rules.dataset]" class="mt-2" />
        </v-card-item>
        <v-card-item>
          <v-text-field :rules="[rules.token]" autocomplete="one-time-code" clearable v-model="token"
            label='wis2box auth token for "collections/stations"'
            :append-icon="showToken ? 'mdi-eye' : 'mdi-eye-off'" 
            :type="showToken ? 'text' : 'password'" @click:append="showToken = !showToken"
            hint='Enter wis2box auth token for "collections/stations"' persistent-token></v-text-field>
        </v-card-item>
        <v-card-actions>
          <v-btn @click="saveStation()" elevation=2>Save</v-btn>
          <v-btn @click="router.push('/station')" elevation=2>Cancel</v-btn>
        </v-card-actions>
      </v-form>
    </v-card>
  </v-sheet>
</template>
<script>
import { defineComponent, ref, onBeforeMount, watch } from "vue";
import { VSheet, VCard, VCardTitle, VCardItem, VForm, VTextField, VBtn, VCardActions, VProgressLinear } from 'vuetify/lib/components/index.mjs';
import { useRouter } from 'vue-router';
import DatasetSelector from '@/components/stations/DatasetSelector.vue';
import LocatorMap from '@/components/LocatorMap.vue';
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
  name: "ImportOSCAR",
  components: {
    VSheet, VCard, VCardTitle, VCardItem, VForm, VTextField, VBtn, VCardActions, LocatorMap,
    CodeListSelector, VProgressLinear, APIStatus, DatasetSelector
  },
  setup() {
    const wsi = ref("");
    // this needs to be moved to a class / pinia model.
    const trimWSI = () => {
      wsi.value = wsi.value.trim();
    };
    const station = ref({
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
        facility_type: {},
        territory_name: {},
        barometer_height: null,
        wmo_region: {},
        url: null,
        datasets: [],
        status: {},
        id: null  // WSI
      },
      _meta: {
        ready: false
      }
    });

    const errorMessage = ref(null);
    const showDialog = ref(false);
    const showLoading = ref(false);
    const token = ref(null);
    const rules = ref({
      validWSI: value => /^0-[0-9]{1,5}-[0-9]{0,5}-[0-9a-zA-Z]{1,16}$/.test(value) || 'Invalid WSI',
      validTSI: value => value && /^[0-9]{1,5}$/.test(value) && value.length > 0 ? true : 'TSI must be set',
      validLongitude: value => (value && isNumber(value) && !(Math.abs(value) > 180 || isNaN(value))) || hasGeometry.value === false ? true : 'Invalid longitude',
      validLatitude: value => (value && isNumber(value) && !(Math.abs(value) > 90 || isNaN(value))) || hasGeometry.value === false ? true : 'Invalid latitude',
      validElevation: value => (value && isNumber(value) && !isNaN(value)) || hasGeometry.value === false ? true : 'Invalid elevation',
      validBarometerHeight: value => (value && isNumber(value) && !isNaN(value)) || !isLandStation.value ? true : 'Invalid barometer height',
      validName: value => value && isAscii(value) && value.length > 0 ? true : 'Name must be set',
      token: value => value && value.length > 0 ? true : 'Please enter the authorization token',
      dataset: value => value && value.length > 0 ? true : 'Select at least one dataset',
      facilityTypeAvailable: () => (facilityTypeOptions.value && facilityTypeOptions.value.length > 0) || 'Facility type list unavailable',
      territoryAvailable: () => (territoryOptions.value && territoryOptions.value.length > 0) || 'Territory list unavailable',
      wmoRegionAvailable: () => (WMORegionOptions.value && WMORegionOptions.value.length > 0) || 'WMO Region list unavailable',
      operatingStatusAvailable: () => (operatingStatusOptions.value && operatingStatusOptions.value.length > 0) || 'Operating status list unavailable'
    });
    const data = ref(null);
    const router = useRouter();
    const formValid = ref(null);
    const hasGeometry = ref(null);
    const isLandStation = ref(null);
    const territoryOptions = ref(null);
    const WMORegionOptions = ref(null);
    const facilityTypeOptions = ref(null);
    const operatingStatusOptions = ref(null);
    const selectedDataset = ref(null);
    const stationForm = ref(null);
    const showToken = ref(false);

    onBeforeMount(async () => {
      territoryOptions.value = await loadCodeList('territory');
      facilityTypeOptions.value = await loadCodeList('facilityType');
      operatingStatusOptions.value = await loadCodeList('operatingStatus');
      WMORegionOptions.value = await loadCodeList('WMORegion');
    });

    // Methods
    
    function isNumber(str) {
      return /^-?(\d+)?(\.\d+)?$/.test(str);
    };

    function isAscii(str) {
      return !/[^\x00-\x7f]/.test(str);
    };

    const loadCodeList = async (codeList) => {
      let data;
      try {
        const clist = await fetch(`${import.meta.env.VITE_BASE_URL}/codelists/${codeList}.json`);
        if (clist.ok) {
          await clist.json().then((d) => data = d);
        } else {
          errorMessage.value = "HTTP error fetching code list, please see console.";
          console.log(clist);
          showDialog.value = true;
          showLoading.value = false;
        }
      } catch (error) {
        errorMessage.value = "HTTP error fetching code list, please see console.";
        showDialog.value = true;
        showLoading.value = false;
        console.log(error);
      }
      return data['@graph'].filter(item => item['@type'] === "skos:Concept");
    };

    const resetSearchForm = () => {
      data.value = null;
      station.value._meta.ready = false;
    };

    const showSearchError = (message) => {
      errorMessage.value = message;
      showDialog.value = true;
      showLoading.value = false;
      resetSearchForm();
    };


    const saveStation = async () => {
      const { valid } = await stationForm.value.validate();
      if (!valid || valid === null) {
        errorMessage.value = "Please correct the highlighted fields before submitting.";
        showDialog.value = true;
        return;
      }
      let apiURL = `${import.meta.env.VITE_API_URL}/collections/stations/items`;
      let leaf = "";
      apiURL = apiURL + leaf;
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

      try {
        const response = await fetch(apiURL, {
          method: 'POST',
          headers: {
            'encode': 'json',
            'Content-Type': 'application/geo+json',
            'Authorization': 'Bearer ' + token.value
          },
          body: JSON.stringify(record)
        });
        if (!response.ok) {
          console.log(record);
          if (response.status == 400) {
            errorMessage.value = "Station already imported, please edit via the station list"
          }
          else if (response.status == 401) {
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
          showLoading.value = false;
        } else {
          errorMessage.value = "Station successfully submitted, redirecting to station viewer.";
          showDialog.value = true;
          showLoading.value = false;
          setTimeout(() => { router.push("/station/" + wsi.value + "?action=view") }, 3000);
        }
      } catch (error) {
        errorMessage.value = "HTTP error posting to API, please see console.";
        showDialog.value = true;
        showLoading.value = false;
        console.log(record);
        console.log(error);
        console.log(apiURL);
      }
    };

    const submit = async () => {
      if (rules.value.validWSI(wsi.value) !== true) {
        errorMessage.value = "Please provide a valid WIGOS Station Identifier";
        showDialog.value = true;
        return;
      }

      data.value = null;
      station.value._meta.ready = false;
      showLoading.value = true;
      let apiURL = `${import.meta.env.VITE_API_URL}/processes/oscar2feature/execution`;
      let payload = {
        "inputs": {
          "wigos_station_identifier": stripHTMLTags(wsi.value)
        }
      };
      // get data
      try {
        const response = await fetch(
          apiURL, {
          method: 'POST',
          headers: {
            'encode': 'json',
            'Content-Type': 'application/json',
            'authorization': 'Bearer ' + token.value
          },
          body: JSON.stringify(payload)
        }
        );
        if (!response.ok) {
          console.log(response);
          console.error(response.status);
          showSearchError("Error fetching form OSCAR/Surface via WIS2box API, please check status of the API and OSCAR/Surface. See console for more details.");
        } else {
          data.value = await response.json();
        }
      } catch (error) {
        console.log(error);
        showSearchError("Error fetching form OSCAR/Surface via WIS2box API, please check status of the API and OSCAR/Surface. See console for more details.");
      }
      if (data.value) {
        if (data.value.error) {
          showSearchError(data.value.error);
        } else if (data.value.feature) {
          station.value.id = data.value.feature.id;
          station.value.type = data.value.feature.type;
          station.value.geometry.type = data.value.feature.geometry.type;
          station.value.geometry.coordinates = data.value.feature.geometry.coordinates;
          station.value.geometry.longitude = station.value.geometry.coordinates[0];
          station.value.geometry.latitude = station.value.geometry.coordinates[1];
          station.value.geometry.elevation = station.value.geometry.coordinates.length === 3 ?
            station.value.geometry.coordinates[2] : null;
          station.value.properties.name = data.value.feature.properties.name;
          station.value.properties.wigos_station_identifier = data.value.feature.properties.wigos_station_identifier;
          station.value.properties.traditional_station_identifier = data.value.feature.properties.traditional_station_identifier;
          station.value.properties.barometer_height = data.value.feature.properties.barometer_height;
          station.value.properties.url = data.value.feature.properties.url;
          station.value.properties.id = data.value.feature.properties.id;
          station.value.properties.facility_type = data.value.feature.properties.facility_type;
          station.value.properties.territory_name = data.value.feature.properties.territory_name;
          station.value.properties.wmo_region = data.value.feature.properties.wmo_region;
          station.value.properties.status = data.value.feature.properties.status;

          station.value._meta.ready = true;
          errorMessage.value = "Station data imported from OSCAR/Surface. Scroll to the bottom of the form and select Save to register the station.";
          showDialog.value = true;
          showLoading.value = false;
        } else {
          console.error("Error fetching station details:", data.value);
          showSearchError("Unexpected response, see logs for further details.");
        }
      }
    };

    const goToManualEntry = () => {
      router.push("/station/");
    };

    watch(() => station.value.properties.facility_type, (newValue) => {
      let facilityType = newValue['skos:notation'];
      // check if facilityType ends with 'Fixed'
      if (facilityType && facilityType.endsWith('Fixed')) {
        hasGeometry.value = true;
        if (facilityType.includes('landFixed')) {
          isLandStation.value = true;
        } else {
          isLandStation.value = false;
        }
      }
      if (facilityType && !facilityType.endsWith('Fixed')) {
        hasGeometry.value = false;
        isLandStation.value = false;
      }
    });

    return {
      wsi,
      errorMessage,
      showDialog,
      rules,
      router,
      station,
      formValid,
      hasGeometry,
      isLandStation,
      saveStation,
      showLoading,
      submit,
      goToManualEntry,
      token,
      selectedDataset,
      trimWSI,
      showToken,
      stationForm
    };
  }
});
</script>

<style scoped>
.station-options {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto minmax(0, 1fr);
  align-items: center;
  gap: 24px;
}

.station-option {
  min-width: 0;
}

.station-manual-option {
  text-align: center;
}

.station-option-divider {
  display: flex;
  align-items: center;
  align-self: stretch;
  color: rgba(0, 0, 0, 0.6);
  font-size: 0.875rem;
}

.station-option-divider::before,
.station-option-divider::after {
  border-left: 1px solid rgba(0, 0, 0, 0.12);
  content: "";
  flex: 1;
}

.station-option-divider span {
  padding: 8px;
}

.station-action {
  text-transform: none;
}

@media (max-width: 600px) {
  .station-options {
    grid-template-columns: minmax(0, 1fr);
    gap: 16px;
  }

  .station-option-divider {
    flex-direction: row;
    justify-content: center;
  }

  .station-option-divider::before,
  .station-option-divider::after {
    border-left: 0;
    border-top: 1px solid rgba(0, 0, 0, 0.12);
  }
}
</style>
