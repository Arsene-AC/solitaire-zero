<template>
  <div class="q-pa-md">
    <q-option-group
      v-model="selectedState"
      inline
      class="q-mb-md"
      :options="stateOptions"
    />
    <q-markup-table separator="cell" flat bordered class="q-pa-md">
      <thead class="bg-teal">
        <tr>
          <th colspan="13">
            <div class="row no-wrap items-center">
              <q-img
                style="width: 50px"
                :ratio="1"
                class="rounded-borders"
              />

              <div class="text-h4 q-ml-md text-black">Table</div>
            </div>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Roi','Pique', selectedState)">K<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Reine','Pique', selectedState)">Q<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Vallet','Pique', selectedState)">J<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Dix','Pique', selectedState)">10<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Neuf','Pique', selectedState)">9<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Huit','Pique', selectedState)">8<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Sept','Pique', selectedState)">7<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Six','Pique', selectedState)">6<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Cinq','Pique', selectedState)">5<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Quatre','Pique', selectedState)">4<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Trois','Pique', selectedState)">3<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Deux','Pique', selectedState)">2<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('As','Pique', selectedState)">A<q-item-section> <q-icon class="icon-rotate" name="spa"></q-icon> </q-item-section></q-item>
          </td>
        </tr>
        <tr>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Roi','Trefle', selectedState)">K<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Reine','Trefle', selectedState)">Q<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Vallet','Trefle', selectedState)">J<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Dix','Trefle', selectedState)">10<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Neuf','Trefle', selectedState)">9<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Huit','Trefle', selectedState)">8<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Sept','Trefle', selectedState)">7<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Six','Trefle', selectedState)">6<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Cinq','Trefle', selectedState)">5<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Quatre','Trefle', selectedState)">4<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Trois','Trefle', selectedState)">3<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('Deux','Trefle', selectedState)">2<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; font-weight: bold" @click="stateChange('As','Trefle', selectedState)">A<q-item-section> <q-icon name="fa-solid fa-clover"></q-icon> </q-item-section></q-item>
          </td>
        </tr>
        <tr>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Roi','Coeur', selectedState)">K<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Reine','Coeur', selectedState)">Q<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Vallet','Coeur', selectedState)">J<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Dix','Coeur', selectedState)">10<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Neuf','Coeur', selectedState)">9<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Huit','Coeur', selectedState)">8<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Sept','Coeur', selectedState)">7<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Six','Coeur', selectedState)">6<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Cinq','Coeur', selectedState)">5<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Quatre','Coeur', selectedState)">4<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Trois','Coeur', selectedState)">3<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Deux','Coeur', selectedState)">2<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
            <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('As','Coeur', selectedState)">A<q-item-section> <q-icon name="favorite"></q-icon> </q-item-section></q-item>
          </td>
        </tr>
        <tr>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Roi','Carreau', selectedState)">K<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Reine','Carreau', selectedState)">Q<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Vallet','Carreau', selectedState)">J<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Dix','Carreau', selectedState)">10<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Neuf','Carreau', selectedState)">9<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Huit','Carreau', selectedState)">8<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Sept','Carreau', selectedState)">7<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Six','Carreau', selectedState)">6<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Cinq','Carreau', selectedState)">5<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Quatre','Carreau', selectedState)">4<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Trois','Carreau', selectedState)">3<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('Deux','Carreau', selectedState)">2<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
          <td class="text-center">
              <q-item clickable style="font-size: x-large; color: crimson; font-weight: bold" @click="stateChange('As','Carreau', selectedState)">A<q-item-section> <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section></q-item>
          </td>
        </tr>
      </tbody>
    </q-markup-table>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    return {
      nom:'',
      fleur:'',
      selectedState: null,
      stateOptions: [
        { label: 'Pioche', value: 'Pioche' },
        { label: 'Ouvert', value: 'Ouvert' },
        { label: 'Caché', value: 'Cache' }
      ],
      nbOuvert: null
    }
  },
  created () {
    const savedState = localStorage.getItem('selectedState');
    if(savedState) {
      this.selectedState = savedState;
    } else {
      this.selectedState = 'Pioche'
    }
  },
  watch: {
    selectedState(newState){
      localStorage.setItem('selectedState', newState);
    }
  },
  methods: {
    stateChange(nomCarte, fleurCarte, etatCarte) {
      const formData = {
        nom: nomCarte,
        fleur: fleurCarte,
        etat: etatCarte
      };
      axios.post('http://localhost/solitaire_backend/changeState.php', formData
      ).then((response) => {
        // window.location.reload();
      }).catch((error) => {
        console.error('Il y a eu une erreur : ', error);
      });
    }
  }
}
</script>
