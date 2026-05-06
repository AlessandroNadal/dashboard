<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-menu-button color="primary"></ion-menu-button>
        </ion-buttons>
        <ion-title>🚀 Negocio</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" class="ion-padding">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">🚀 Negocio</ion-title>
        </ion-toolbar>
      </ion-header>

      <ion-grid class="dashboard-grid">
        <!-- ROW 1: 3 completely different stat types -->
        <ion-row class="ion-row-1">

          <!-- BOX 1: Follower Growth (number + trend) -->
          <ion-col size="6" size-lg="4">
            <div class="box">
              <div class="stat-card">
                <div class="stat-label">👥 Seguidores</div>
                <div class="stat-number">2.4M</div>
                <div class="stat-trend positive">▲ +12.3% este mes</div>
              </div>
            </div>
          </ion-col>

          <!-- BOX 2: Post Frequency (radial/donut progress) -->
          <ion-col size="6" size-lg="4">
            <div class="box">
              <div class="stat-card donut-card">
                <div class="stat-label">📅 Posts esta semana</div>
                <div class="donut-wrapper">
                  <svg viewBox="0 0 80 80" class="donut-svg">
                    <circle cx="40" cy="40" r="32" fill="none" stroke="#2a2a2a" stroke-width="10"/>
                    <circle cx="40" cy="40" r="32" fill="none" stroke="#10B981" stroke-width="10"
                            stroke-dasharray="140.74 60.88" stroke-linecap="round"
                            transform="rotate(-90 40 40)"/>
                  </svg>
                  <div class="donut-center">
                    <span class="donut-value">7</span>
                    <span class="donut-max">/10</span>
                  </div>
                </div>
                <div class="stat-trend positive">Meta semanal al 70%</div>
              </div>
            </div>
          </ion-col>

          <!-- BOX 3: Avg Response Time (single KPI with status) -->
          <ion-col size="6" size-lg="4">
            <div class="box">
              <div class="stat-card">
                <div class="stat-label">⚡ Tiempo de Respuesta</div>
                <div class="stat-number">1h 24m</div>
                <div class="kpi-badge good">🟢 Muy bueno</div>
              </div>
            </div>
          </ion-col>

        </ion-row>

        <!-- ROW 2: 2 more unique stat types -->
        <ion-row class="ion-row-2">

          <!-- BOX 4: Weekly Reach Bar Chart -->
          <ion-col size="12" size-lg="7">
            <div class="box chart-box">
              <div class="chart-card">
                <div class="chart-title">📊 Alcance Semanal</div>
                <div class="bar-chart">
                  <div class="bar-group" v-for="(day, i) in weeklyData" :key="i">
                    <div class="bar-value">{{ day.value }}</div>
                    <div class="bar-fill" :style="{ height: day.height + 'px' }"></div>
                    <div class="bar-label">{{ day.label }}</div>
                  </div>
                </div>
              </div>
            </div>
          </ion-col>

          <!-- BOX 5: Audience Demographics (horizontal split bars) -->
          <ion-col size="12" size-lg="5">
            <div class="box">
              <div class="engagement-card">
                <div class="chart-title">🌍 Audiencia por Región</div>
                <div class="demo-list">
                  <div class="demo-row" v-for="item in audienceData" :key="item.country">
                    <div class="demo-flag">{{ item.flag }}</div>
                    <div class="demo-info">
                      <div class="demo-top">
                        <span class="demo-country">{{ item.country }}</span>
                        <span class="demo-pct">{{ item.pct }}%</span>
                      </div>
                      <div class="demo-track">
                        <div class="demo-fill" :style="{ width: item.pct + '%' }"></div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </ion-col>

        </ion-row>
      </ion-grid>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonButtons, IonContent, IonHeader, IonMenuButton,
  IonPage, IonTitle, IonToolbar, IonGrid, IonRow, IonCol
} from '@ionic/vue';

const weeklyData = [
  { label: 'Lun', value: '180K', height: 60 },
  { label: 'Mar', value: '280K', height: 100 },
  { label: 'Mié', value: '340K', height: 130 },
  { label: 'Jue', value: '240K', height: 85 },
  { label: 'Vie', value: '320K', height: 115 },
  { label: 'Sáb', value: '370K', height: 140 },
  { label: 'Dom', value: '300K', height: 108 },
];

const audienceData = [
  { flag: '🇲🇽', country: 'México',        pct: 38 },
  { flag: '🇪🇸', country: 'España',         pct: 24 },
  { flag: '🇦🇷', country: 'Argentina',      pct: 16 },
  { flag: '🇨🇴', country: 'Colombia',       pct: 12 },
  { flag: '🌐', country: 'Otros',           pct: 10 },
];
</script>

<style scoped>
/* ── Layout ── */
ion-row { overflow: hidden; }
ion-col { --ion-grid-column-padding: 10px; }

.box {
  background: #1E1E1E;
  height: 100%;
  border-radius: 8px;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

@media (min-width: 992px) {
  ion-grid { height: 100%; }
  .ion-row-1 { height: 40%; max-height: 40%; }
  .ion-row-2 { height: 60%; max-height: 60%; }
}

/* ── BOX 1 & 3: Simple stat card ── */
.stat-card {
  padding: 12px 16px;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.stat-label {
  font-size: 11px;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 4px;
}

.stat-number {
  font-size: 2rem;
  font-weight: 800;
  color: #fff;
  line-height: 1.1;
}

.stat-trend {
  font-size: 11px;
  margin-top: 4px;
}
.stat-trend.positive { color: #10B981; }
.stat-trend.negative { color: #EF4444; }

.kpi-badge {
  margin-top: 6px;
  display: inline-block;
  font-size: 11px;
  padding: 3px 8px;
  border-radius: 20px;
  width: fit-content;
}
.kpi-badge.good { background: #052e1c; color: #10B981; }

/* ── BOX 2: Donut card ── */
.donut-card {
  align-items: center;
  text-align: center;
}

.donut-wrapper {
  position: relative;
  width: 72px;
  height: 72px;
  margin: 6px auto;
}

.donut-svg {
  width: 100%;
  height: 100%;
}

.donut-center {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: row;
  gap: 1px;
}

.donut-value {
  font-size: 18px;
  font-weight: 800;
  color: #fff;
}

.donut-max {
  font-size: 11px;
  color: #888;
  margin-top: 4px;
}

/* ── BOX 4: Bar chart ── */
.chart-box { align-items: stretch; }

.chart-card {
  width: 100%;
  height: 100%;
  padding: 14px 16px 10px;
  display: flex;
  flex-direction: column;
}

.chart-title {
  font-size: 11px;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  margin-bottom: 10px;
}

.bar-chart {
  display: flex;
  align-items: flex-end;
  justify-content: space-around;
  flex: 1;
  gap: 6px;
  padding-bottom: 4px;
}

.bar-group {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: 1;
  gap: 4px;
}

.bar-value {
  font-size: 9px;
  color: #aaa;
}

.bar-fill {
  width: 100%;
  max-width: 32px;
  background: #10B981;
  border-radius: 4px 4px 0 0;
  min-height: 4px;
}

.bar-label {
  font-size: 9px;
  color: #666;
}

/* ── BOX 5: Audience demographics ── */
.engagement-card {
  width: 100%;
  height: 100%;
  padding: 14px 16px;
  display: flex;
  flex-direction: column;
}

.demo-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex: 1;
  justify-content: center;
}

.demo-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.demo-flag {
  font-size: 18px;
  flex-shrink: 0;
}

.demo-info {
  flex: 1;
}

.demo-top {
  display: flex;
  justify-content: space-between;
  margin-bottom: 4px;
}

.demo-country {
  font-size: 12px;
  color: #ccc;
}

.demo-pct {
  font-size: 12px;
  font-weight: 700;
  color: #10B981;
}

.demo-track {
  height: 6px;
  background: #2a2a2a;
  border-radius: 3px;
  overflow: hidden;
}

.demo-fill {
  height: 100%;
  background: #10B981;
  border-radius: 3px;
}
</style>