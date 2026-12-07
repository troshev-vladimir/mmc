<template lang="pug">
  .mmc-flash__table-box
    table.mmc-flash__table
      thead.mmc-flash__thead
        tr.mmc-flash__trow
          th.mmc-flash__th.text-small {{ $t('name') }}
          th.mmc-flash__th.text-small {{ $t('price') }}
          th.mmc-flash__th.text-small.text-center {{ $t('equipment') }}
          th.mmc-flash__th.text-small.hide-on-tablet {{ $t('options') }}
          th.mmc-flash__th.text-small.hide-on-mobile {{ $t('brand') }}
      tbody.mmc-flash__body
        tr.mmc-flash__row(v-for="(module, i) in modules", :key="i")
          td.mmc-flash__cell.mmc-flash__cell_name
            .mmc-flash__name-box
              label.mmc-flash__check
                input.mmc-flash__check-input(
                  type="checkbox",
                  :value="module.id",
                  v-model="modulesId"
                  @change="changeModules"
                )
                span.mmc-flash__check-box
                a.mmc-flash__name(
                  @click.prevent="openModalDescription(module)"
                  :href="getModuleNewsUrl(module)"
                ) {{ getName(module.names) }}
            .mmc-flash__descr-note(v-if="getDescription(module.descr)")
              .mmc-flash__descr-note-box(v-html="getDescription(module.descr)")
          td.mmc-flash__cell {{ getPrice(module.price) }}
          td.mmc-flash__cell.text-center
            button.mmc-flash__equipment(
              v-if="module.id !== 'MmcKeyWh'"
              type="button"
              :aria-label="$t('equipment-hint.' + getEquipment(module.id))"
            )
              img.mmc-flash__equipment-image(
                :src="getEquipment(module.id) === 'hw' ? '/img/mmc-flash/adapter-equipment.webp' : '/img/mmc-flash/obd-equipment.webp'"
                width="64" height="36" alt="" loading="lazy"
              )
              span {{ getEquipment(module.id) === 'hw' ? 'MMC HW' : 'J2534' }}
              span.mmc-flash__option-note(role="tooltip") {{ $t('equipment-hint.' + getEquipment(module.id)) }}
            span(v-else) —
          td.mmc-flash__cell.hide-on-tablet
            div(v-if="module.id === 'MmcKeyWh'")
            ul.mmc-flash__option-list(v-else-if="module.options.length" )
              li.mmc-flash__option-item(v-for="(option, i) in module.options", :key="i") {{option.icon}}
                span.mmc-flash__option-note(v-if="getTitle(option.descr)") {{getTitle(option.descr)}}
          td.mmc-flash__cell.hide-on-mobile
            .logo(v-if="module.id === 'MmcKeyWh'")
              img.mmc-flash__cell-image(:src="`/img/logommc.svg`", :alt="`Логотип`" loading="lazy")
            .logo(v-else-if="module.id === '61'")
              picture.mmc-flash__cell-picture
                source(
                  :srcset="`/img/mmc-flash/AllBrands_54.webp`"
                  type="image/webp"
                )
                img.mmc-flash__cell-image(
                  :src="`/img/mmc-flash/AllBrands_54.jpg`",
                  :alt="`Логотип`"
                  loading="lazy"
                  title="All"
                )
            ul.mmc-flash__cell-brands(v-else)
              li.mmc-flash__cell-brand(v-for="(brand, i) in module.brands", :key="i")
                picture.mmc-flash__cell-picture
                  source(
                    :srcset="`/img/mmc-flash/${getBrand(brand)}_54.webp`"
                    type="image/webp"
                  )
                  img.mmc-flash__cell-image(
                    :src="`/img/mmc-flash/${getBrand(brand)}_54.jpg`"
                    :alt="`Логотип ${brand}`"
                    loading="lazy"
                    :title="brand"
                  )
                span.mmc-flash__cell-note(v-if="brand") {{brand}}
</template>

<script lang="ts">
import { Component, Prop, Vue, Watch } from "vue-property-decorator";
import { MmcStoreInterface } from "@/interfaces/mmc-store";
import numberFormatter from "@/additionally/formatters";

const equipmentByModule: Record<string, "hw" | "j2534"> = {};

@Component({})
export default class TheMmcTableCopy extends Vue {
  @Prop(String) readonly value!: string;
  @Prop(Array) readonly modules!: Array<MmcStoreInterface.Module>;
  @Prop(Array) readonly checkedModulesId!: Array<string>;
  @Prop(String) readonly currencyName!: string;

  query = "";
  prevSearchText: string | null = null;
  modulesId: Array<string> = [];
  isOpenModalDescription = false;
  description = "";

  getEquipment(id: string): "hw" | "j2534" {
    // Temporary preview: replace random assignment with the equipment field from the API.
    if (!equipmentByModule[id]) {
      equipmentByModule[id] = Math.random() < 0.5 ? "hw" : "j2534";
    }
    return equipmentByModule[id];
  }

  getName(names: Array<MmcStoreInterface.ModuleName>): string {
    const name: MmcStoreInterface.ModuleName = names.find(
      (item) => item.lang === this.$i18n.locale
    ) || { lang: "", value: "" };
    return name.value || this.$i18n.tc("no-name");
  }

  changeModules() {
    this.$emit("select-modules", this.modulesId);
  }

  getTitle(descr: Array<MmcStoreInterface.ModuleDescr>) {
    const currentDescr: MmcStoreInterface.ModuleDescr = descr.find(
      (item) => item.lang === this.$i18n.locale
    ) || { lang: "", value: "" };
    return currentDescr.value;
  }

  getPrice(price: Array<MmcStoreInterface.ModulePrice>): string {
    const current = price.find((item) => item.cur === this.currencyName);
    if (current) return numberFormatter(current.price, true);
    return "0";
  }

  getDescription(descr: Array<MmcStoreInterface.ModuleDescr>): string {
    const currentDescriptionLang = descr.find(
      (item) => item.lang === this.$i18n.locale
    ) || { lang: "", value: "" };
    return currentDescriptionLang.value;
  }

  getBrand(brand: string) {
    return brand.replace(/\s/g, "");
  }

  getModuleNewsUrl(module: MmcStoreInterface.Module): string {
    return location.origin + '/news/' + module.id
  }

  openModalDescription(module: MmcStoreInterface.Module) {
    if (module.id === 'MmcKey' || module.id == '61' || module.id == 'MmcKeyWh') {
      if(!this.modulesId.includes(module.id)) {
        this.modulesId.push(module.id)
      }else{
        this.modulesId = this.modulesId.filter(id => id !== module.id)
      }
      this.changeModules()
      return;
    }

    // const newsHref = 'https://mmcflash.ru' + '/news/'
    const newsHref = this.getModuleNewsUrl(module)
    window.open(newsHref, '_blank');
  }

  get selectedModulesNames() {
    return this.modules.filter(module => this.modulesId.includes(module.id)).map(el => this.getName(el.names))
  }

  mounted() {
    this.query = this.value;
    this.modulesId = this.checkedModulesId;
    const selectedModule = this.$route.query.module
    if (selectedModule) {
      this.modulesId = [selectedModule] as Array<string>
      this.changeModules()
      this.$toasted.success(`${this.$t("preselectedModule")} (${this.selectedModulesNames.join(', ')})`, {
        icon: "check",
      });
    }
  }

  @Watch("checkedModulesId")
  onWatchCheckedModulesId() {
    this.modulesId = this.checkedModulesId;
  }
}
</script>

<style lang="scss" scoped>
.mmc-flash__equipment-image {
  height: 36px;
  object-fit: contain;
}

.mmc-flash__equipment {
  position: relative;
  font-size: 12px;

  .mmc-flash__option-note {
    bottom: calc(100% + 8px);
    left: auto;
    right: 0;
    text-align: left;

    &::before,
    &::after {
      left: auto;
      right: 24px;
    }
  }
}

@media screen and (max-width: 600px) {
  .mmc-flash__th,
  .mmc-flash__cell {
    padding: 10px 8px;
  }

  .mmc-flash__cell_name {
    padding-right: 40px;
  }
}
</style>

<i18n>
{
  "ru": {
    "placeholder": "Искать",
    "name": "Наименование",
    "price": "Цена",
    "equipment": "Оборудование",
    "equipment-hint": {
      "hw": "Для работы требуется устройство MMC Flash HW.",
      "j2534": "Для работы требуется совместимый J2534-адаптер. Устройство MMC Flash HW не требуется."
    },
    "options": "Опции",
    "brand": "Бренд",
    "empty": "Ничего не найдено по запросу",
    "loading": "Загрузка",
    "no-nane": "Без названия",
    "all-brands": "подходит для всех",
    "preselectedModule": "Модуль выбран"
  },
  "en": {
    "placeholder": "Search",
    "name": "Name",
    "price": "Price",
    "equipment": "Equipment",
    "equipment-hint": {
      "hw": "An MMC Flash HW device is required.",
      "j2534": "A compatible J2534 adapter is required. An MMC Flash HW device is not required."
    },
    "options": "Options",
    "brand": "Brand",
    "empty": "Nothing found on request",
    "loading": "Loading",
    "no-name": "No name",
    "all-brands": "suitable for everyone",
    "preselectedModule": "Module selected"
  }
}
</i18n>
