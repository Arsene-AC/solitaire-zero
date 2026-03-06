<template v-slot:prepend="scope">
  <div class="row items-center justify-center q-gutter-sm">
    <q-btn
      flat
      dense
      round
      icon="start"
      aria-label="Menu"
      @click="resetState"
    />
    <q-select
      v-model="selectedOption"
      :options="options"
      option-label="name"
      option-value="value"
      emit-value
      map-options
      label="Corrigez une carte"
      outlined
      :loading="loading"
      clearable
    />
    <q-btn
      class="q-mt-md"
      color="primary"
      label="Corriger"
      :disable="!selectedOption"
      @click="corrigerCarte(selectedOption)"
    />
  </div>
  <q-page class="flex flex-center">
    <div class="q-pa-md">
      <q-markup-table separator="cell" flat bordered>
        <thead class="bg-teal">
          <tr>
            <th colspan="13">
              <div class="row no-wrap items-center">
                <q-img style="width: 0px" :ratio="1" class="rounded-borders" />
                <div class="text-h4 q-ml-md text-black">
                  Dans la pioche : {{ nbPioche || "-" }} / 24
                </div>
              </div>
            </th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[0] == 'Pioche'"
                >K<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[1] == 'Pioche'"
                >Q<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[2] == 'Pioche'"
                >J<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[3] == 'Pioche'"
                >10<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[4] == 'Pioche'"
                >9<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[5] == 'Pioche'"
                >8<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[6] == 'Pioche'"
                >7<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[7] == 'Pioche'"
                >6<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[8] == 'Pioche'"
                >5<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[9] == 'Pioche'"
                >4<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[10] == 'Pioche'"
                >3<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[11] == 'Pioche'"
                >2<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[12] == 'Pioche'"
                >A<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
          </tr>
          <tr>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[13] == 'Pioche'"
                >K<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[14] == 'Pioche'"
                >Q<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[15] == 'Pioche'"
                >J<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[16] == 'Pioche'"
                >10<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[17] == 'Pioche'"
                >9<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[18] == 'Pioche'"
                >8<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[19] == 'Pioche'"
                >7<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[20] == 'Pioche'"
                >6<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[21] == 'Pioche'"
                >5<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[22] == 'Pioche'"
                >4<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[23] == 'Pioche'"
                >3<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[24] == 'Pioche'"
                >2<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[25] == 'Pioche'"
                >A<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
          </tr>
          <tr>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[26] == 'Pioche'"
                >K<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[27] == 'Pioche'"
                >Q<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[28] == 'Pioche'"
                >J<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[29] == 'Pioche'"
                >10<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[30] == 'Pioche'"
                >9<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[31] == 'Pioche'"
                >8<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[32] == 'Pioche'"
                >7<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[33] == 'Pioche'"
                >6<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[34] == 'Pioche'"
                >5<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[35] == 'Pioche'"
                >4<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[36] == 'Pioche'"
                >3<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[37] == 'Pioche'"
                >2<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[38] == 'Pioche'"
                >A<q-icon name="favorite"
              /></q-label>
            </td>
          </tr>
          <tr>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[39] == 'Pioche'"
                >K<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[40] == 'Pioche'"
                >Q<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[41] == 'Pioche'"
                >J<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[42] == 'Pioche'"
                >10<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[43] == 'Pioche'"
                >9<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[44] == 'Pioche'"
                >8<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[45] == 'Pioche'"
                >7<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[46] == 'Pioche'"
                >6<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[47] == 'Pioche'"
                >5<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[48] == 'Pioche'"
                >4<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[49] == 'Pioche'"
                >3<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[50] == 'Pioche'"
                >2<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[51] == 'Pioche'"
                >A<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
          </tr>
        </tbody>
      </q-markup-table>
    </div>
    <div class="q-pa-md"></div>
    <div class="q-pa-md">
      <q-markup-table separator="cell" flat bordered>
        <thead class="bg-teal">
          <tr>
            <th colspan="13">
              <div class="row no-wrap items-center">
                <q-img style="width: 0px" :ratio="1" class="rounded-borders" />

                <div class="text-h4 q-ml-md text-black">
                  Cachées : {{ nbCache || "-" }} / 21
                </div>
              </div>
            </th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[0] == 'Cache'"
                >K<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[1] == 'Cache'"
                >Q<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[2] == 'Cache'"
                >J<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[3] == 'Cache'"
                >10<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[4] == 'Cache'"
                >9<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[5] == 'Cache'"
                >8<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[6] == 'Cache'"
                >7<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[7] == 'Cache'"
                >6<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[8] == 'Cache'"
                >5<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[9] == 'Cache'"
                >4<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[10] == 'Cache'"
                >3<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[11] == 'Cache'"
                >2<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[12] == 'Cache'"
                >A<q-icon
                  :name="`img:src/assets/Pique.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
          </tr>
          <tr>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[13] == 'Cache'"
                >K<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[14] == 'Cache'"
                >Q<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[15] == 'Cache'"
                >J<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[16] == 'Cache'"
                >10<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[17] == 'Cache'"
                >9<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[18] == 'Cache'"
                >8<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[19] == 'Cache'"
                >7<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[20] == 'Cache'"
                >6<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[21] == 'Cache'"
                >5<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[22] == 'Cache'"
                >4<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[23] == 'Cache'"
                >3<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[24] == 'Cache'"
                >2<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
            <td class="text-center" style="font-size: large">
              <q-label v-if="etats[25] == 'Cache'"
                >A<q-icon
                  :name="`img:src/assets/Trefle.png`"
                  class="icon-image"
                  style="width: 18px; height: 18px"
                ></q-icon
              ></q-label>
            </td>
          </tr>
          <tr>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[26] == 'Cache'"
                >K<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[27] == 'Cache'"
                >Q<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[28] == 'Cache'"
                >J<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[29] == 'Cache'"
                >10<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[30] == 'Cache'"
                >9<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[31] == 'Cache'"
                >8<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[32] == 'Cache'"
                >7<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[33] == 'Cache'"
                >6<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[34] == 'Cache'"
                >5<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[35] == 'Cache'"
                >4<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[36] == 'Cache'"
                >3<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[37] == 'Cache'"
                >2<q-icon name="favorite"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[38] == 'Cache'"
                >A<q-icon name="favorite"
              /></q-label>
            </td>
          </tr>
          <tr>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[39] == 'Cache'"
                >K<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[40] == 'Cache'"
                >Q<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[41] == 'Cache'"
                >J<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[42] == 'Cache'"
                >10<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[43] == 'Cache'"
                >9<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[44] == 'Cache'"
                >8<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[45] == 'Cache'"
                >7<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[46] == 'Cache'"
                >6<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[47] == 'Cache'"
                >5<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[48] == 'Cache'"
                >4<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[49] == 'Cache'"
                >3<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[50] == 'Cache'"
                >2<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
            <td class="text-center" style="color: crimson; font-size: large">
              <q-label v-if="etats[51] == 'Cache'"
                >A<q-icon name="fa-solid fa-diamond"
              /></q-label>
            </td>
          </tr>
        </tbody>
      </q-markup-table>
    </div>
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
                <q-img style="width: 50px" :ratio="1" class="rounded-borders" />

                <div class="text-h4 q-ml-md text-black">
                  Table (Ouvertes : {{ nbOuvert || "-" }} / 52)
                </div>
              </div>
            </th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Roi', 'Pique', selectedState)"
                v-if="etats[0] != 'Ouvert'"
                >K<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Reine', 'Pique', selectedState)"
                v-if="etats[1] != 'Ouvert'"
                >Q<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Vallet', 'Pique', selectedState)"
                v-if="etats[2] != 'Ouvert'"
                >J<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Dix', 'Pique', selectedState)"
                v-if="etats[3] != 'Ouvert'"
                >10<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Neuf', 'Pique', selectedState)"
                v-if="etats[4] != 'Ouvert'"
                >9<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Huit', 'Pique', selectedState)"
                v-if="etats[5] != 'Ouvert'"
                >8<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Sept', 'Pique', selectedState)"
                v-if="etats[6] != 'Ouvert'"
                >7<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Six', 'Pique', selectedState)"
                v-if="etats[7] != 'Ouvert'"
                >6<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Cinq', 'Pique', selectedState)"
                v-if="etats[8] != 'Ouvert'"
                >5<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Quatre', 'Pique', selectedState)"
                v-if="etats[9] != 'Ouvert'"
                >4<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Trois', 'Pique', selectedState)"
                v-if="etats[10] != 'Ouvert'"
                >3<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Deux', 'Pique', selectedState)"
                v-if="etats[11] != 'Ouvert'"
                >2<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('As', 'Pique', selectedState)"
                v-if="etats[12] != 'Ouvert'"
                >A<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Pique.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
          </tr>
          <tr>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Roi', 'Trefle', selectedState)"
                v-if="etats[13] != 'Ouvert'"
                >K<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Reine', 'Trefle', selectedState)"
                v-if="etats[14] != 'Ouvert'"
                >Q<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Vallet', 'Trefle', selectedState)"
                v-if="etats[15] != 'Ouvert'"
                >J<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Dix', 'Trefle', selectedState)"
                v-if="etats[16] != 'Ouvert'"
                >10<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Neuf', 'Trefle', selectedState)"
                v-if="etats[17] != 'Ouvert'"
                >9<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Huit', 'Trefle', selectedState)"
                v-if="etats[18] != 'Ouvert'"
                >8<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Sept', 'Trefle', selectedState)"
                v-if="etats[19] != 'Ouvert'"
                >7<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Six', 'Trefle', selectedState)"
                v-if="etats[20] != 'Ouvert'"
                >6<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Cinq', 'Trefle', selectedState)"
                v-if="etats[21] != 'Ouvert'"
                >5<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Quatre', 'Trefle', selectedState)"
                v-if="etats[22] != 'Ouvert'"
                >4<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Trois', 'Trefle', selectedState)"
                v-if="etats[23] != 'Ouvert'"
                >3<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('Deux', 'Trefle', selectedState)"
                v-if="etats[24] != 'Ouvert'"
                >2<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; font-weight: bold"
                @click="stateChange('As', 'Trefle', selectedState)"
                v-if="etats[25] != 'Ouvert'"
                >A<q-item-section>
                  <q-icon
                    :name="`img:src/assets/Trefle.png`"
                    size="28px"
                  ></q-icon> </q-item-section
              ></q-item>
            </td>
          </tr>
          <tr>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Roi', 'Coeur', selectedState)"
                v-if="etats[26] != 'Ouvert'"
                >K<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Reine', 'Coeur', selectedState)"
                v-if="etats[27] != 'Ouvert'"
                >Q<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Vallet', 'Coeur', selectedState)"
                v-if="etats[28] != 'Ouvert'"
                >J<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Dix', 'Coeur', selectedState)"
                v-if="etats[29] != 'Ouvert'"
                >10<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Neuf', 'Coeur', selectedState)"
                v-if="etats[30] != 'Ouvert'"
                >9<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Huit', 'Coeur', selectedState)"
                v-if="etats[31] != 'Ouvert'"
                >8<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Sept', 'Coeur', selectedState)"
                v-if="etats[32] != 'Ouvert'"
                >7<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Six', 'Coeur', selectedState)"
                v-if="etats[33] != 'Ouvert'"
                >6<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Cinq', 'Coeur', selectedState)"
                v-if="etats[34] != 'Ouvert'"
                >5<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Quatre', 'Coeur', selectedState)"
                v-if="etats[35] != 'Ouvert'"
                >4<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Trois', 'Coeur', selectedState)"
                v-if="etats[36] != 'Ouvert'"
                >3<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Deux', 'Coeur', selectedState)"
                v-if="etats[37] != 'Ouvert'"
                >2<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('As', 'Coeur', selectedState)"
                v-if="etats[38] != 'Ouvert'"
                >A<q-item-section>
                  <q-icon name="favorite"></q-icon> </q-item-section
              ></q-item>
            </td>
          </tr>
          <tr>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Roi', 'Carreau', selectedState)"
                v-if="etats[39] != 'Ouvert'"
                >K<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Reine', 'Carreau', selectedState)"
                v-if="etats[40] != 'Ouvert'"
                >Q<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Vallet', 'Carreau', selectedState)"
                v-if="etats[41] != 'Ouvert'"
                >J<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Dix', 'Carreau', selectedState)"
                v-if="etats[42] != 'Ouvert'"
                >10<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Neuf', 'Carreau', selectedState)"
                v-if="etats[43] != 'Ouvert'"
                >9<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Huit', 'Carreau', selectedState)"
                v-if="etats[44] != 'Ouvert'"
                >8<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Sept', 'Carreau', selectedState)"
                v-if="etats[45] != 'Ouvert'"
                >7<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Six', 'Carreau', selectedState)"
                v-if="etats[46] != 'Ouvert'"
                >6<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Cinq', 'Carreau', selectedState)"
                v-if="etats[47] != 'Ouvert'"
                >5<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Quatre', 'Carreau', selectedState)"
                v-if="etats[48] != 'Ouvert'"
                >4<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Trois', 'Carreau', selectedState)"
                v-if="etats[49] != 'Ouvert'"
                >3<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('Deux', 'Carreau', selectedState)"
                v-if="etats[50] != 'Ouvert'"
                >2<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
            <td class="text-center">
              <q-item
                clickable
                style="font-size: x-large; color: crimson; font-weight: bold"
                @click="stateChange('As', 'Carreau', selectedState)"
                v-if="etats[51] != 'Ouvert'"
                >A<q-item-section>
                  <q-icon name="fa-solid fa-diamond"></q-icon> </q-item-section
              ></q-item>
            </td>
          </tr>
        </tbody>
      </q-markup-table>
    </div>
    <q-separator></q-separator>
  </q-page>
</template>

<style scoped>
/* .icon-rotate { */
/* transform: rotate(180deg); Rotation de 180 degrés */
/* } */
.icon-image {
  /* Ajoute des styles spécifiques si nécessaire */
  object-fit: contain;
}
</style>

<script>
import { Notify } from "quasar";
import { ref, onMounted } from "vue";

export default {
  data() {
    return {
      nom: "",
      fleur: "",
      etats: [],
      selectedState: null,
      stateOptions: [
        // { label: 'Correction', value: 'Correction'},
        { label: "Pioche", value: "Pioche" },
        { label: "Ouvert", value: "Ouvert" },
      ],
      nbPioche: null,
      nbOuvert: null,
      nbCache: null,
      showRectify: false,
      selectedOption: ref(null),
      options: ref([]),
      loading: ref(false),
    };
  },
  async mounted() {
    this.getOptions();
  },
  created() {
    this.findState();
    const savedState = localStorage.getItem("selectedState");
    if (savedState) {
      this.selectedState = savedState;
    } else {
      this.selectedState = "Pioche";
    }
  },
  watch: {
    selectedState(newState) {
      localStorage.setItem("selectedState", newState);
    },
  },
  methods: {
    async findState() {
      try {
        const response = await this.$api.get("/api/findState");
        this.etats = response.data.map((item) => item.etat_carte);
        const countOccurrences = (array, value) =>
          array.filter((item) => item === value).length;
        this.nbPioche = countOccurrences(this.etats, "Pioche");
        this.nbOuvert = countOccurrences(this.etats, "Ouvert");
        this.nbCache = countOccurrences(this.etats, "Cache");
      } catch (error) {
        Notify.create({
          type: "negative",
          message:
            error.response.data.error ||
            "Erreur lors de l'obtention de l'etat des cartes",
        });
      }
    },
    async stateChange(nomCarte, fleurCarte, etatCarte) {
      try {
        await this.$api.post("/api/changeState", {
          nom: nomCarte,
          fleur: fleurCarte,
          etat: etatCarte,
        });
        window.location.reload();
      } catch (error) {
        Notify.create({
          type: "negative",
          message:
            ("Erreur lors du changement de l'etat de la carte : ", error),
        });
      } finally {
        // window.location.reload();
      }
    },
    async resetState() {
      try {
        await this.$api.post("/api/resetState");
        Notify.create({
          type: "positive",
          message: "L'etat des cartes a été réinitialisé avec succès",
        });
      } catch (error) {
        Notify.create({
          type: "negative",
          message:
            error.response.data.error ||
            "Erreur lors de la réinitialisation de l'etat des cartes",
        });
      } finally {
        window.location.reload();
      }
    },
    async getOptions() {
      this.loading = true;
      try {
        // Exemple : appel vers ton API
        const { data } = await this.$api.get("/api/getCards");
        // data pourrait ressembler à :
        // [{ id: 1, champ1: "Carte", champ2: "Pique" }, { id: 2, champ1: "Carte", champ2: "Cœur" }]

        this.options = data.map((item) => ({
          name: `${item.id}) ${item.nom_carte}, ${item.fleur_carte}`, // ← concaténation ici
          value: item.id, // ← ou autre clé unique
        }));
      } catch (error) {
        console.error("Erreur lors du chargement :", error);
      } finally {
        this.loading = false;
      }
    },
    async corrigerCarte(id) {
      // Vérifie que quelque chose est sélectionné
      if (!id) {
        this.$q.notify({
          color: "negative",
          message: "Veuillez d'abord sélectionner une carte",
        });
        return;
      }

      try {
        await this.$api.post("/api/correctCard", { id });
        window.location.reload();
      } catch (error) {
        Notify.create({
          type: "negative",
          message:
            ("Erreur lors de la correction de l'etat de la carte : ", error),
        });
      } finally {
        // window.location.reload();
      }
    },
  },
  components: {
    // 'rectify-error': import('components/RectifyError.vue')
  },
};
</script>
