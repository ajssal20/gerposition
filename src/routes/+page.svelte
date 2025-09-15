<script>
  let latitude;
  let longitude;
  let accuracy;
function getLocation() {
navigator.geolocation.getCurrentPosition(showPosition);
}

function showPosition(position) {
latitude = position.coords.latitude;
longitude = position.coords.longitude;
accuracy = position.coords.accuracy;
}
</script>
<button on:click={getLocation}>Get Standort</button>


{#if latitude && longitude && accuracy}
<p>Breitengrad: {latitude}</p>
<p>Längengrad: {longitude}</p>
<p>Accuracy: {accuracy}</p>
{/if}



