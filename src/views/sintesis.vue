<template lang="pug">
.curso-main-container.pb-3
  BannerInterno(icono="fas fa-sitemap" titulo="Síntesis")
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5
    p El diseño y la estructura de un sitio web en WordPress constituyen competencias técnicas y analíticas que requieren planificar y organizar un entorno digital a partir de las necesidades del usuario. Para ello, es fundamental comprender la naturaleza del sistema de gestión de contenidos (CMS), diferenciar las modalidades de la plataforma (WordPress.com y WordPress.org) y reconocer los distintos entornos de instalación, ya sean locales o remotos. Asimismo, la diagramación del sitio exige comprender la relación entre el #[i back end] y el #[i front end], establecer una arquitectura de la información mediante categorías, etiquetas y tipos de contenidos, y configurar menús de navegación y enlaces permanentes accesibles y legibles. Estos elementos permiten desarrollar sitios web organizados, funcionales y fáciles de navegar, garantizando una experiencia de usuario coherente y acorde con los objetivos del proyecto.
    

    .row.justify-content-center
      .col-lg-10.mb-5.bgs.p-4.brad
        figure
          img(src="@/assets/curso/sintesis.svg", alt="Diagrama del diseño de sitios web en WordPress que muestra fundamentos, entornos de instalación, interfaz (back end y Front end), arquitectura de la información y usabilidad.")
      .col-auto
        a.anexo.mb-5(:href="obtenerLink('/downloads/Sintesis.pdf')" target="_blank")
          .anexo__icono
            img(src="@/assets/bullets/icono-pdf.svg")
          .anexo__texto
            p Anexo. Síntesis

</template>

<script>
export default {
  name: 'Sintesis',
  data: () => ({
    // variables de vue
  }),
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
  updated() {
    this.$aosRefresh()
  },
}
</script>

<style lang="sass"></style>
