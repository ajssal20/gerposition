<script>
  let latitude;
  let longitude;
  let accuracy;
  let country;
  let city;
  let street;

  async function getLocation() {
    navigator.geolocation.getCurrentPosition(async (position) => {
      latitude = position.coords.latitude;
      longitude = position.coords.longitude;
      accuracy = position.coords.accuracy;

      const res = await fetch(
        `https://nominatim.openstreetmap.org/reverse?lat=${latitude}&lon=${longitude}&format=json`
      );
      const data = await res.json();
      country = data.address.country; 
      city = data.address.city; 


    });
  }
</script>

<button on:click={getLocation}>Get Standort</button>

{#if latitude && longitude && accuracy}
  <p>Breitengrad: {latitude}</p>
  <p>Längengrad: {longitude}</p>
  <p>Genauigkeit: {accuracy} </p>
  <p>Land: {country}</p>
  <p>City: {city}</p>

{/if}
