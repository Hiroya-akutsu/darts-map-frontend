<template>
  <div v-if="error" class="error">
    {{ errorLog }}
  </div>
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
const errorLog = ref('');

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

if (error.value) {
  errorLog.value = '店舗情報の読み込みに失敗しました。画面をリロードしてやり直してください。'
}
</script>

<style scoped>
.error {
  position: absolute;
  z-index: 100;
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
  max-width: calc(100% - 120px);
  padding: 10px 16px;
  border-left: 4px solid #d93025;
  border-radius: 6px;
  background-color: #fdecea;
  color: #8a1c14;
  font-size: 14px;
  line-height: 1.5;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
}
</style>
