<script>
export default {
  name: "image-card"
}
</script>

<template>

  <div class ="container">
    <h1>You can pay with</h1>
      <div class="image-cards-container">

        <div class="image-card">
          <img src="../../../assets/logo-yape.png" alt="Yape">

        </div>
        <div class="image-card">
          <img src="../../../assets/logo-plin.png" alt="Plin">
        </div>

        <div class="image-card">
          <img src="../../../assets/logo-mastercard.png" alt="Mastercard">
        </div>

        <div class="image-card">
          <img src="../../../assets/logo-visa.png" alt="Visa">
        </div>

      </div>
    </div>
</template>

<style scoped>

.image-cards-container {
  display: flex;
  justify-content: center; /* Centra la imagen horizontalmente */
  flex-wrap: wrap;
}

.image-card {
  height: 80px; /* Altura de cada tarjeta de imagen */
  margin: 60px; /* Espaciado entre las tarjetas */
  padding: 5px; /* Espaciado interno de la tarjeta */
  flex: 0 0 200px;
}

.image-card img {
  max-width: 100%; /* Ajusta el tamaño máximo de la imagen al 100% de la tarjeta */
  max-height: 100%; /* Ajusta el tamaño máximo de la imagen al 100% de la tarjeta */
}
/* Agrega un efecto de escala al pasar el cursor sobre las imágenes */
.image-card img:hover {
  transform: scale(1.1); /* Aumenta el tamaño de la imagen al 110% */
  transition: transform 0.3s ease; /* Agrega una transición suave al efecto */
}
h1{
  font-size: 30px; /* Ajusta el tamaño del texto */
  margin-top: 60px; /* Ajusta el margen superior para separar el título de las tarjetas */
  font-weight: normal; /* Ajusta el peso de la fuente a negrita */
  text-align: center; /* Centra el texto horizontalmente */
}
@media (min-width: 1024px) {
  .image-card {
    flex: 0 0 200px; /* Images will not go smaller than 200px */
  }
}

/* Styles for medium screens */
@media (min-width: 768px) and (max-width: 1023px) {
  .image-card {
    flex: 0 0 150px; /* Images will not go smaller than 150px */
  }
}

/* Styles for small screens */
@media (max-width: 767px) {
  .image-card {
    flex: 0 0 100px; /* Images will not go smaller than 100px */
  }
}
</style>





