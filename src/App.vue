<script setup>  
  import { ref, computed, watch } from 'vue'
  import { useFhemStore } from '@/stores/fhem'  
  import { useDisplay } from 'vuetify'
  import router from '@/router'
  import AppNavigation from './components/AppNavigation.vue'
  import OptionsMenu from './components/OptionsMenu.vue'
  import PanelCard from './components/PanelCard.vue'
  import classicLogo from '@/assets/logo_v4.png'

  const fhem = useFhemStore()
  const { mobile } = useDisplay()
  
  const drawer = ref(!mobile.value && !fhem.app.header.hideNavigation)
  const titleText = ref(null)
  const headerHeight = ref(64)
  watch(() => fhem.modernDesign, enabled => {
    document.documentElement.classList.toggle('modern-design', enabled)
  }, { immediate: true })

  function fitHeader() {
    headerHeight.value = Math.max(64, Math.ceil(titleText.value?.getBoundingClientRect().height || 0) + 16)
  }

  watch(titleText, (element, previous, onCleanup) => {
    fitHeader()
    if (!element) return
    const observer = new ResizeObserver(fitHeader)
    observer.observe(element)
    onCleanup(() => observer.disconnect())
  })

  const viewTitle = computed(() => {
    let navPath = [],
        navIdx,
        res

    if(fhem.app.currentView && !/^panel=/.test(fhem.app.currentView)) {
      navPath.push(...fhem.app.navigation)

      for(const navNode of fhem.app.currentView.split('->')) {
        navIdx = navPath.map((e) => e.name).indexOf(navNode)
        if(navIdx !== -1) {
          res = fhem.replacer(navPath[navIdx].title, '') || navNode
          if(navPath[navIdx].group && navPath[navIdx].group.length > 0) {
            navPath = navPath[navIdx].group
          }
        } else {
          res = navNode
        }
      }
    }
    
    if (/^panel=/.test(fhem.app.currentView)) {
      const panelName = fhem.app.currentView.split('=')[1]
      const panel = fhem.app.panelList.find(item => item.name === panelName)
      return panel && fhem.handleDefs(panel.status.title, ['title'], ['']).title || panelName
    }

    return res || 'Home'
  })

  function showInternals() {
    router.push({ name: 'internals', query: router.currentRoute.value.query })
  }
</script>

<template>
  <v-app class="noselect">
    <v-layout>
      <v-overlay
        :model-value="fhem.app.threads.length > 0"
        class="align-center justify-center">
        <v-progress-circular
          indeterminate          
          size="64">          
        </v-progress-circular>
      </v-overlay>

      <v-navigation-drawer v-model="drawer" :class="{ 'app-drawer': fhem.modernDesign }" color="secondary" :order="fhem.modernDesign && !mobile ? -1 : 0" :temporary="fhem.app.header.hideNavigation">
        <template v-slot:prepend>
          <svg v-if="fhem.modernDesign" class="drawer-brand" viewBox="0 0 220 32" role="img" aria-label="FHEMApp 4">
            <text x="0" y="27" textLength="91" lengthAdjust="spacingAndGlyphs">FHEM</text>
            <path d="M96 16 112 6l9 5V7h3v6l4 3v10h-26" fill="none"
              stroke="currentColor" stroke-width="3.2" stroke-linejoin="round"/>
            <text x="136" y="27" font-weight="635" textLength="68" lengthAdjust="spacingAndGlyphs">APP</text>
            <text x="208" y="14" font-size="14" font-weight="560">4</text>
          </svg>
          <template v-else>
            <v-img :src="classicLogo" alt="FHEMApp 4"/>
            <v-divider/>
          </template>
        </template>

        <v-list :class="{ 'app-navigation': fhem.modernDesign }">
          <AppNavigation :items="fhem.app.navigation"/>
        </v-list>
    
        <v-divider v-if="!fhem.modernDesign"/>
        <v-row no-gutters :class="fhem.modernDesign ? 'drawer-version' : 'mx-2 my-1'">
          <v-col>
            {{ fhem.app.version }}
          </v-col>
          <v-col cols="2" class="text-right">
            <v-icon :icon="fhem.app.isReady ? 'mdi-sync' : 'mdi-alert'" size="small"></v-icon>
          </v-col>
        </v-row>
        <v-divider v-if="!fhem.modernDesign"/>

      </v-navigation-drawer>

      <v-app-bar v-if="fhem.app.isLoaded" :flat="fhem.modernDesign" :height="headerHeight" :order="mobile || !fhem.modernDesign ? -1 : 0" :color="fhem.app.settings.loglevel > 6 ? 'error' : fhem.modernDesign ? 'background' : 'primary'">
        <template v-if="fhem.app.header.imageUrl && fhem.app.settings.loglevel < 7" v-slot:image>
          <v-img :src="fhem.app.header.imageUrl" cover :gradient="fhem.app.header.imageGradient"></v-img>        
        </template>

        <template v-slot:prepend>
          <v-app-bar-nav-icon v-if="mobile || fhem.app.header.hideNavigation" @click.stop="drawer = !drawer"></v-app-bar-nav-icon>
          <time v-if="!fhem.modernDesign && !mobile && fhem.app.header.showTime" class="text-h5">{{ $d(fhem.app.header.time, fhem.app.header.timeFormat) }}</time>
        </template>

        <span v-if="!fhem.modernDesign && !mobile && fhem.app.header.showDate" class="text-h5">{{ $d(fhem.app.header.time, fhem.app.header.dateFormat) }}</span>
        <v-toolbar-title v-if="fhem.app.header.showTitle && (fhem.modernDesign || mobile)" :class="fhem.modernDesign ? 'app-title' : 'text-h5'">
          <span ref="titleText" class="page-title-text" @vue:updated="fitHeader">{{ $route.name === 'settings' ? $t('_app.settings.title') : $route.name === 'internals' ? $t('_app.internals.title') : viewTitle }}</span>
        </v-toolbar-title>

        <template v-slot:append>
          <time v-if="fhem.modernDesign && !mobile && fhem.app.header.showTime" class="app-time">{{ $d(fhem.app.header.time, fhem.app.header.timeFormat) }}</time>
          <span v-if="fhem.modernDesign && !mobile && fhem.app.header.showDate" class="app-date">{{ $d(fhem.app.header.time, fhem.app.header.dateFormat) }}</span>
          <v-btn v-if="fhem.app.settings.loglevel > 6" icon="mdi-information" @click="showInternals()"></v-btn>
          <OptionsMenu/>
        </template>
      </v-app-bar>

      <v-main>
        <v-container fluid :class="fhem.modernDesign ? 'app-content' : 'pa-2'">
          <v-alert v-if="fhem.app.message && fhem.app.message.type"
            closable            
            :type="fhem.app.message.type"
            :title="$t(fhem.app.message.title)"
            :text="$t(fhem.app.message.text)"
            class="mb-2 mx-1"
            @click:close="fhem.app.message = false"
            >
          </v-alert>

          <template v-if="fhem.app.popOutList.length > 0 && !/=maximized$/.test(fhem.app.currentView)">
            <v-dialog 
              v-model="fhem.app.popOutList[0].show" 
              :width="fhem.app.popOutList[0].width" 
              opacity="60%"
              persistent           
              class="noselect"
              >
              <v-sheet>
                <PanelCard :panel="fhem.app.panelList[fhem.app.popOutList[0].panel]" :popoutIdx="0"/>
              </v-sheet>
            </v-dialog>
          </template>

          <RouterView />
        </v-container>
      </v-main>
    </v-layout>
  </v-app>
</template>
