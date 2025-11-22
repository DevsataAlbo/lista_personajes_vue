<template>
  <div class="container mt-5">
    <div class="row">
      <div class="col-12">
        <div class="header-section text-center mb-5">
          <h1 class="display-4 text-white mb-3">Lista de Personajes</h1>
          <p class="lead text-white">Colección de personajes Pokemon</p>
        </div>
      </div>
    </div>

    <div class="row g-4">
      <div
        class="col-md-6 col-lg-4"
        v-for="personaje in personajes"
        :key="personaje.id">
        <div class="card personaje-card shadow-lg h-100">
          <div class="card-header bg-primary text-white">
            <h3 class="card-title mb-0">{{ personaje.nombre }}</h3>
          </div>
          <div class="card-body">
            <p class="card-text">{{ personaje.descripcion }}</p>
            <div class="personaje-id">
              <small class="text-muted">ID: {{ personaje.id }}</small>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="row mt-5">
      <div class="col-12">
        <div class="card shadow-lg">
          <div class="card-body text-center">
            <h4 class="mb-3">Estadísticas</h4>
            <p class="mb-0">
              <strong>Total de personajes:</strong> {{ personajes.length }}
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// Array de personajes (datos definidos en un objeto)
const personajes = ref([
  {
    id: "1",
    nombre: "Pikachu",
    descripcion: "Es un Pokémon de tipo eléctrico. Es la mascota oficial de Pokémon y uno de los personajes más reconocidos de la franquicia."
  },
  {
    id: "2",
    nombre: "Kakuna",
    descripcion: "Es un Pokémon de tipo bicho y veneno. Se encuentra en estado de capullo, preparándose para su evolución final."
  },
  {
    id: "3",
    nombre: "Beedrill",
    descripcion: "Es un Pokémon de tipo bicho y veneno. Tiene aguijones venenosos en sus brazos y cola que utiliza para atacar."
  },
  {
    id: "4",
    nombre: "Metapod",
    descripcion: "Es un Pokémon de tipo bicho. Su cuerpo está protegido por una dura coraza mientras espera evolucionar."
  },
  {
    id: "5",
    nombre: "Rattata",
    descripcion: "Es un Pokémon de tipo normal. Es muy común y puede adaptarse a cualquier entorno. Tiene dientes que nunca dejan de crecer."
  }
])
</script>

<style scoped>
.header-section {
  padding: 2rem 0;
}

.header-section h1 {
  font-weight: 700;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
}

.header-section p {
  font-size: 1.2rem;
  text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.3);
}

.personaje-card {
  border-radius: 1rem;
  border: none;
  transition: all 0.3s ease;
  animation: fadeIn 0.5s ease-in-out;
}

.personaje-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 1rem 3rem rgba(0, 0, 0, 0.3) !important;
}

.card-header {
  padding: 1.25rem;
  border-radius: 1rem 1rem 0 0 !important;
}

.card-title {
  font-size: 1.5rem;
  font-weight: 700;
  text-transform: capitalize;
}

.card-body {
  padding: 1.5rem;
}

.card-text {
  color: #495057;
  line-height: 1.6;
  font-size: 1rem;
  margin-bottom: 1rem;
}

.personaje-id {
  padding-top: 0.5rem;
  border-top: 1px solid #e9ecef;
}

.card {
  border-radius: 1rem;
  border: none;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Animación escalonada para las cards */
.col-md-6:nth-child(1) .personaje-card {
  animation-delay: 0.1s;
}

.col-md-6:nth-child(2) .personaje-card {
  animation-delay: 0.2s;
}

.col-md-6:nth-child(3) .personaje-card {
  animation-delay: 0.3s;
}

.col-md-6:nth-child(4) .personaje-card {
  animation-delay: 0.4s;
}

.col-md-6:nth-child(5) .personaje-card {
  animation-delay: 0.5s;
}

@media (max-width: 768px) {
  .header-section h1 {
    font-size: 2rem;
  }

  .header-section p {
    font-size: 1rem;
  }

  .card-title {
    font-size: 1.25rem;
  }

  .card-text {
    font-size: 0.9rem;
  }
}
</style>
