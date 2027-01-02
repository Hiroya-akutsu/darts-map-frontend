<template>
  <ClientOnly>
    <MglMap
      :map-style="style"
      :center="center"
      :zoom="zoom"
      height="100vh"
    >
      <MglNavigationControl />
      <MglMarker
        v-for="shop in data"
        :coordinates="[shop.longitude, shop.latitude]"
        :key="shop.id"
      >
        <MglPopup
          :close-on-click="true"
        >
          <div>
            <h3>{{ shop.name }}</h3>
            <p>住所 <br>
              {{ shop.address }}</p>
            <p>営業時間 <br>
              {{ shop.opening_hours }}
            </p>
          </div>
        </MglPopup>
      </MglMarker>
    </MglMap>
  </ClientOnly>
</template>

<script setup>
const config = useRuntimeConfig();

const style = `https://api.maptiler.com/maps/jp-gsi-standard/style.json?key=${config.public.maptilerKey}`;
const center = [139.622, 35.466];
const zoom = 15;
const { data, error } = await useFetch(
  `${config.public.apiBaseUrl}/shops`,
  {
    headers: {
      Accept: 'application/json'
    }
  }
)
</script>
