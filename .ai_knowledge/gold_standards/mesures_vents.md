# GOLD STANDARD - Dashboard Mesures de vents
**Description :** : Exemple parfait pour la gestions des dates, l'utilisation de timeline et création de visualisation spécifiques.


<!-- SITE SPECIFIC VARIABLES -->

<!-- Dates for windspead at 150m -->
{{date_150q = '2025/04/02'; ""}}
{{date_fin_150q = '2025/07/16'; ""}}
{{date_150p = '2025-04-02'; ""}}
{{date_fin_150p = '2025-07-16'; ""}}
{{parameters_150 = {'q':'timestamp<2025/07/17'}; ""}}

<!-- Info ménages: commune et périmetre -->
{{info_commune = "Billens-Hennens au 31.12.2023:";""}}
{{nb_menages_commune = 432; ""}}
{{info_perimeter = "Côte du Glâney (Billens-Hennens, Siviriez, Ursy et Romont) au 31.12.2023:";""}}
{{nb_menages_perimeter = 6256; ""}}


<ods-dataset-context
    context="eolien,
								eolienperiodique,
                                eolienperiodique150m,
								filtreeolien,
								rosedesvents,
								dateanalysis"
    eolien-domain="opendata.fr.ch"
    eolienperiodique-domain="opendata.fr.ch"
    eolienperiodique150m-domain="opendata.fr.ch"
    filtreeolien-domain="opendata.fr.ch"
    rosedesvents-domain="opendata.fr.ch"
    dateanalysis-domain="opendata.fr.ch"
    eolien-dataset="08_02_eolien_glaney"
    eolienperiodique-dataset="08_02_eolien_glaney"
    eolienperiodique150m-dataset="08_02_eolien_glaney"
    filtreeolien-dataset="08_02_eolien_glaney"
    rosedesvents-dataset="08_02_rose_des_vents_glaney"
    dateanalysis-dataset="08_02_eolien_glaney"
    rosedesvents-apikey="a26e6c6e2236eb2899ce14db2a589bcc48d611e6ab3b4d9e9694ac32"
    eolienperiodique150m-parameters="parameters_150"
    ng-init="values = {};
								selected = {}"
>
    <!-- CONTENT PAGE PRINCIPALE -->
    <!-- Titre du Tableau de bord -->
    <div class="title">
        <h1>Mesures de vents à la Côte du Glâney</h1>
    </div>
    <div class="row">
        <div class="col-sm-3"></div>
        <div class="col-sm-3 column-button">
            <a
                href="https://www.fr.ch/fribourg-vents/cote-du-glaney-avec-espace-didactique/"
                class="btn"
                target="_blank"
            >
                Lien vers le site 'fribourg-vents.ch'
            </a>
        </div>
        <div class="col-sm-3 column-button">
            <a
                href="https://opendata.fr.ch/explore/dataset/08_02_eolien_glaney/table/?sort=timestamp"
                class="btn"
                target="_blank"
            >
                Télécharger les données
            </a>
        </div>
        <div class="col-sm-3"></div>
    </div>

    <!-- TAB SELECTOR -->
    <div ng-init="tabselector = 'quotidien'">
        <div class="tabs">
            <!-- Les onglets permettent de changer la vue affichée en modifiant la variable 'tabselector' -->
            <a
                class="tab"
                ng-click="tabselector = 'quotidien'; selected = {}"
                ng-class="{ activetab: tabselector == 'quotidien' }"
            >
                Quotidien
            </a>
            <a
                class="tab"
                ng-click="tabselector = 'periodique'; selected = {}"
                ng-class="{ activetab: tabselector == 'periodique' }"
            >
                Périodique
            </a>
        </div>
        <div class="ods-box">
            <div class="container-fluid">
                <!-- CONTENT PAGE QUOTIDIEN -->
                <!-- DATE SELECT-->
{{speed_chart = 'ms'; ""}}
{{speed_value = 1; ""}}
<div
    ods-adv-analysis="dates"
    ods-adv-analysis-context="filtreeolien"
    ods-adv-analysis-group-by="date_format(timestamp, 'YYYY/MM/dd') as dat"
    ods-adv-analysis-order-by="dat DESC"
>
    {{values.dates = dates; ""}}
</div>

<!-- filtre sur la date du jour -->
<div ods-datetime="now">
    {{eolien.parameters['refine.timestamp'].length==0 ? (eolien.parameters['q.timestamp'] =  (now | moment: 'YYYY-MM-DD')) :  eolien.parameters['refine.timestamp']; "" }}
</div>

<!-- PAGE CONTENT  -->

<div ng-if="tabselector == 'quotidien'">
<h4>NOTE : Les données présentées sont des données brutes, dans lesquelles des valeurs peuvent manquer – par exemple en raison d'un fort givrage ou d'une panne de courant temporaire. L'analyse ultérieure des données par le mandataire suivra les normes internationales de l'énergie éolienne : les données manquantes et non plausibles seront identifiées, compensées par des données corrigées provenant de capteurs redondants et prises en compte lors du calcul des statistiques de vent à long terme dans la mesure du possible.</h4>
    <!-- date selector -->
    <div class="row">
        <div class="col-sm-3">
            <!-- Empty col -->
        </div>
        <div class="col-sm-6">
            <div class="filters_container">
                <!-- Dropdown zone starts here -->

                <div class="ods-select">
                    {{selected.date.length == 0 ? selected.date = [(values.dates[0].dat)] : (selected.date| moment:'YYYY/MM/DD') ; ""}}
                    <ods-select
                        options="values.dates "
                        selected-values="selected.date"
                        label-modifier="dat"
                        value-modifier="dat"
                        placeholder="Sélectionner une date"
                    ></ods-select>
                    {{eolien.parameters['q'] = 'timestamp=' + (selected.date |date); "" }}

                    <!-- Dropdown zone ends here -->
                </div>
                <!-- Dropdown zone ends here -->
            </div>
        </div>
        <div class="col-sm-3">
            <!-- Empty col -->
        </div>
    </div>

    <!-- vitesse du vent - description -->
    <div class="row">
        <div class="descriptionfirst">
            <div class="col-sm-10">
                
                <h2 class="description-title-first">
                    {{show_150m_q = (date_fin_150q == NULL && selected.date >= date_150q)
                        || ((date_fin_150q != NULL) && (selected.date >= date_150q) && (selected.date <= date_fin_150q)) ;""}}
                    <div ng-if="show_150m_q">
                        Evolution de la vitesse moyenne du vent à 150, 99, 80 et 60 mètres
                    </div>
                    <div ng-if="!show_150m_q">
                        Evolution de la vitesse moyenne du vent à 99, 80 et 60 mètres
                    </div>
                </h2>
                <p class="description-text">
                    <div ng-if="show_150m_q">
                        Vitesse du vent mesurée à 4 hauteurs différentes et moyennée sur 10 minutes grâce à un LiDAR (150 mètres), un anémomètre ultrasonique 3D (99 mètres) et des anémomètres Thies First Class (80 et 60 mètres) certifiés selon IEC 61400-12-1 (2005-1).
                    </div>
                    <div ng-if="!show_150m_q">
                        Vitesse du vent mesurée à 3 hauteurs différentes et moyennée sur 10 minutes grâce à un anémomètre ultrasonique 3D (99 mètres) et des anémomètres Thies First Class (80 et 60 mètres) certifiés selon IEC 61400-12-1 (2005-1).
                    </div>
                </p>
            </div>
        </div>
        <div class="col-sm-2">
            <button
                class="btn"
                ng-click="speed_chart = speed_chart == 'ms' ? 'kmh' : 'ms'"
            >
                Convertir en
                {{ speed_chart === "ms" ? "Km/h" : "m/s" }}
                
            </button>
        </div>
    </div>
    <!-- vitesse du vent - chart -->
    <div class="row">
        {{speed_value = (speed_chart == "ms") ? 1 : 3.6 ; ""}}
        {{chart_150 = show_150m_q ? "ff_150_lidar_avg" : ""; ""}}
        <ods-chart
            display-legend="true"
            label-x=""
            single-y-axis="true"
            single-y-axis-label="Vitesse moyenne du vent"
            scientific-display="false"
            align-month="true"
            class="no-bg"
        >
            <ods-chart-query
                context="eolien"
                field-x="timestamp"
                maxpoints="0"
                timescale="minute"
            >
                <ods-chart-serie
                    expression-y="ff_top_sonic_max"
                    multiplier={{speed_value}}
                    chart-type="scatter"
                    function-y="SUM"
                    color="#376092"
                    scientific-display="true"
                    label-y="Vitesse du vent maximale à 99m [{{speed_chart}}]"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y={{chart_150}}
                    multiplier={{speed_value}}
                    chart-type="line"
                    function-y="SUM"
                    color="#203957"
                    scientific-display="true"
                    label-y="Vitesse du vent à 150m [{{speed_chart}}]"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y="ff_top_sonic_avg"
                    multiplier={{speed_value}}
                    chart-type="line"
                    function-y="SUM"
                    color="#376092"
                    scientific-display="true"
                    label-y="Vitesse du vent moyenne à 99m [{{speed_chart}}]"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y="ff_80_thies_avg"
                    multiplier={{speed_value}}
                    chart-type="line"
                    function-y="SUM"
                    color="#558ed5"
                    scientific-display="true"
                    label-y="Vitesse du vent à 80m [{{speed_chart}}]"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y="ff_60_thies_avg"
                    multiplier={{speed_value}}
                    chart-type="line"
                    function-y="SUM"
                    color="#c6d9f1"
                    scientific-display="true"
                    label-y="Vitesse du vent à 60m [{{speed_chart}}]"
                >
                </ods-chart-serie>
            </ods-chart-query>
        </ods-chart>
    </div>
    <!-- Fin vitesse du vent -->

    <!-- production - description -->
    <div class="row">
        <div class="description">
            <h2 class="description-title">
                Estimation de la puissance moyenne
            </h2>
            <p class="description-text">
                Calcul de la puissance moyenne sur 10 minutes qu’une éolienne de type
                <a
                    href="https://www.enercon.de/en/turbines/e-138-ep3"
                    target="_blank"
                >
                    Enercon E-138
                </a>
                aurait produite grâce aux vitesses de vent mesurées à une hauteur de 100 mètres.
            </p>
        </div>
    </div>
    <!-- production - chart -->
    <div class="row">
        <ods-chart
            display-legend="true"
            label-x=""
            scientific-display="false"
            align-month="true"
            class="no-bg"
            single-y-axis="true"
            single-y-axis-label="Puissance moyennée sur 10 minutes [kW]"
            max="4500"
            step="500"
        >
            <ods-chart-query
                context="eolien"
                field-x="timestamp"
                maxpoints="0"
                timescale="minute"
            >
                <ods-chart-serie
                    chart-type="line"
                    function-y="SUM"
                    expression-y="power"
                    color="#376092"
                    label-y="Puissance moyennée sur 10 minutes [kW]"
                ></ods-chart-serie>
            </ods-chart-query>
        </ods-chart>
    </div>
    <!-- Fin production -->

    <!-- temperature -description -->
    <div class="row">
        <div class="description">
            <h2 class="description-title">
                Température et humidité relative moyennes
            </h2>
            <p class="description-text">
                Mesure de la température et humidité par capteur Rotronic moyennée sur 10 minutes.
            </p>
        </div>
    </div>
    <!-- temperature - chart -->
    <div class="row">
        <ods-chart
            scientific-display="false"
            align-month="true"
            class="no-bg"
            label-x=""
        >
            <ods-chart-query
                context="eolien"
                field-x="timestamp"
                maxpoints="0"
                timescale="minute"
            >
                <ods-chart-serie
                    chart-type="line"
                    function-y="SUM"
                    expression-y="tt_99_avg"
                    color="#77933c"
                    label-y="Température moyennée [°C]"
                ></ods-chart-serie>
                <ods-chart-serie
                    chart-type="line"
                    function-y="SUM"
                    expression-y="rh_99_avg"
                    color="#558ed5"
                    label-y=" Humidité relative moyennée [%]"
                ></ods-chart-serie>
            </ods-chart-query>
        </ods-chart>
    </div>
    <!-- Fin temperature -->

    <!-- direction - description -->
    <div class="row">
        <div class="description">
            <h2 class="description-title">
                Direction du vent moyenne
            </h2>
            <p class="description-text">
                Direction du vent mesurée par un anémomètre ultrasonique 3D moyennée sur 10 minutes (0°: Nord, 90°: Est, 180°: Sud, 270°: Ouest).
            </p>
        </div>
    </div>
    <!-- direction - chart -->
    <div class="row">
        <ods-chart
            scientific-display="false"
            align-month="true"
            class="no-bg"
            label-x=""
            single-y-axis="true"
            display-legend="true"
            single-y-axis-label="Direction du vent moyennée [°]"
            min="0"
            max="360"
            step="45"
        >
            <ods-chart-query
                context="eolien"
                field-x="timestamp"
                maxpoints="0"
                timescale="minute"
            >
                <ods-chart-serie
                    expression-y="360"
                    chart-type="area"
                    function-y="CONSTANT"
                    color="#edede9"
                    scientific-display="true"
                    label-y="Nord"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y="315"
                    chart-type="area"
                    function-y="CONSTANT"
                    color="#d6ccc2"
                    scientific-display="true"
                    label-y="Ouest"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y="225"
                    chart-type="area"
                    function-y="CONSTANT"
                    color="#f5ebe0"
                    scientific-display="true"
                    label-y="Sud"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y="135"
                    chart-type="area"
                    function-y="CONSTANT"
                    color="#e3d5ca"
                    scientific-display="true"
                    label-y="Est"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    expression-y="45"
                    chart-type="area"
                    function-y="CONSTANT"
                    color="#edede9"
                    scientific-display="true"
                    label-y="Nord"
                >
                </ods-chart-serie>
                <ods-chart-serie
                    chart-type="scatter"
                    function-y="SUM"
                    expression-y="dd_top_sonic_avg"
                    color="#376092"
                    label-y="Direction du vent moyennée [°]"
                >
                </ods-chart-serie>
            </ods-chart-query>
        </ods-chart>
    </div>
    <!-- Fin direction -->
</div>


                <!-- CONTENT PAGE PERIODIQUE-->
                <!-- INTIALISING VARIABLES -->
{{period = 'hour'; ""}}
{{nbdays = 10 ; ""}}
{{speed_chart = 'ms'; ""}}
{{speed_value = 1; ""}}

<!-- PAGE PERIODIQUE SLIDER SETTINGS-->
<div ng-if="tabselector == 'periodique'">
<h4>NOTE : Les données présentées sont des données brutes, dans lesquelles des valeurs peuvent manquer – par exemple en raison d'un fort givrage ou d'une panne de courant temporaire. L'analyse ultérieure des données par le mandataire suivra les normes internationales de l'énergie éolienne : les données manquantes et non plausibles seront identifiées, compensées par des données corrigées provenant de capteurs redondants et prises en compte lors du calcul des statistiques de vent à long terme dans la mesure du possible.</h4>
  <section class="sticky-wrapper">
    <div
      class="row"
      ng-init="bounds = {'min':values.dates[values.dates.length-1].dat, 'max':values.dates[0].dat, 'from': (values.dates[0].dat| momentadd : 'days' : -9| moment : 'YYYY/MM/DD'| stringify), 'to':values.dates[0].dat}"
    >
      <div class="slider-container">
        <ods-date-range-slider
          context="eolienperiodique"
          date-format="DD MMM YYYY"
          initial-from="{{ bounds.from }}"
          initial-to="{{ bounds.to }}"
          date-field="timestamp"
          start-bound="bounds.min"
          end-bound="bounds.max"
          from="obj.from"
          to="obj.to"
        >
        </ods-date-range-slider>

        {{rosedesvents.parameters['q.daterangeslider'] =
					eolienperiodique.parameters['q.daterangeslider'] ; ""}}

        {{eolienperiodique150m.parameters['q.daterangeslider'] =
					eolienperiodique.parameters['q.daterangeslider'] ; ""}}

        {{ nbdays = (obj.to | momentdiff : obj.from : 'days') + 1 ; "" }}
        {{period = (nbdays > 30) ? 'day' : 'hour' ; ""}}
      </div>
    </div>
  </section>

  <!-- PAGE CONTENT -->

  <!-- TABLE CONTENT -->
  <!--  under 30 days -->
  <div ng-if="nbdays <= 30">
    <!-- Data -->
    <div class="row">
        <div
            ods-adv-analysis="myData"
            ods-adv-analysis-context="eolienperiodique"
            ods-adv-analysis-select="   AVG(ff_top_sonic_avg) as vit_moyenne,
                                        AVG(ff_top_sonic_avg)*3.6 as vit_moyenne_kmh,
                                        count(ff_top_sonic_avg) * 100.0 / count(*) as disp_data,
                                        AVG(tt_99_avg) as temp_moyenne, sum(productible) as productible_moyen"
            ods-adv-analysis-group-by="date_format(timestamp, 'dd/MM/YYYY') as days"
        >
            <!-- Table -->
            <ods-adv-table
                data="myData"
                sticky-header="true"
                columns-options="{
                                            days: {
                                            label: 'Date'
                                            },
                                            vit_moyenne: {
                                            label: 'Vitesse moyenne [m/s]',
                                            decimals: 2
                                            },
                                            vit_moyenne_kmh: {
                                            label: 'Vitesse moyenne [km/h]',
                                            decimals: 2
                                            },
                                            disp_data: {
                                            label: 'Disponibilité des données [%]',
                                            decimals: 1
                                            },
                                            temp_moyenne: {
                                            label: 'Température moyenne [°C]',
                                            decimals: 1
                                            },
                                            productible_moyen: {
                                            label: 'Productible [kWh]',
                                            decimals: 0
                                            }
                                        }"
            >
            </ods-adv-table>
            <!-- Data - averages -->
            <div
                ods-adv-analysis="moyennedata"
                ods-adv-analysis-context="eolienperiodique"
                ods-adv-analysis-select="   {{ myData.length }} as jours,
                                            AVG(ff_top_sonic_avg) as vit_moyenne,
                                            AVG(ff_top_sonic_avg)*3.6 as vit_moyenne_kmh,
                                            count(ff_top_sonic_avg) * 100.0 / count(*) as disp_data,
                                            AVG(tt_99_avg) as temp_moyenne,
                                            sum(productible) as productible_moyen"
            >
                <!-- Table - averages -->
                <ods-adv-table
                    data="moyennedata"
                    sticky-header="true"
                    columns-options="{
                                                jours: {
                                                label: 'Jours (total)'
                                                },
                                                vit_moyenne: {
                                                label: 'Vitesse moyenne [m/s]',
                                                decimals: 2
                                                },
                                                vit_moyenne_kmh: {
                                                label: 'Vitesse moyenne [km/h]',
                                                decimals: 2
                                                },
                                                disp_data: {
                                                label: 'Disponibilité des données [%]',
                                                decimals: 1
                                                },
                                                temp_moyenne: {
                                                label: 'Température moyenne [°C]',
                                                decimals: 1
                                                },
                                                productible_moyen: {
                                                label: 'Productible [kWh]',
                                                decimals: 0
                                                }
                                            }"
                >
                </ods-adv-table>
            </div>
        </div>
    </div>
</div>
    <!-- fin Table-->

  <!-- over 30 days -->
  <div ng-if="nbdays > 30">
    <!-- Data -->
    <div class="row">
        <div
            ods-adv-analysis="myData"
            ods-adv-analysis-context="eolienperiodique"
            ods-adv-analysis-select="   AVG(ff_top_sonic_avg) as vit_moyenne,
                                        AVG(ff_top_sonic_avg)*3.6 as vit_moyenne_kmh,
                                        count(ff_top_sonic_avg) * 100.0 / count(*) as disp_data,
                                        AVG(tt_99_avg) as temp_moyenne, sum(productible) as productible_moyen"
            ods-adv-analysis-group-by="date_format(timestamp, 'MM/YYYY') as months"
        >
            <!-- Table -->
            <ods-adv-table
                data="myData"
                sticky-header="true"
                columns-options="{
                                                                    months: {
                                                                    label: 'Mois'
                                                                    },
                                                                    vit_moyenne: {
                                                                    label: 'Vitesse moyenne [m/s]',
                                                                    decimals: 2
                                                                    },
                                                                    vit_moyenne_kmh: {
                                                                    label: 'Vitesse moyenne [km/h]',
                                                                    decimals: 2
                                                                    },
                                                                    disp_data: {
                                                                    label: 'Disponibilité des données [%]',
                                                                    decimals: 1
                                                                    },
                                                                    temp_moyenne: {
                                                                    label: 'Température moyenne [°C]',
                                                                    decimals: 1
                                                                    },
                                                                    productible_moyen: {
                                                                    label: 'Productible [kWh]',
                                                                    decimals: 0
                                                                    }
                                                                    }"
            >
            </ods-adv-table>
            <!-- Data - averages -->
            <div
                ods-adv-analysis="moyennedata"
                ods-adv-analysis-context="eolienperiodique"
                ods-adv-analysis-select="   {{myData.length}} as mois,
                                            AVG(ff_top_sonic_avg) as vit_moyenne,
                                            AVG(ff_top_sonic_avg)*3.6 as vit_moyenne_kmh,   
                                            count(ff_top_sonic_avg) * 100.0 / count(*) as disp_data,                                        
                                            AVG(tt_99_avg) as temp_moyenne,
                                            sum(productible) as productible_moyen"
            > 
                <!-- Table - averages -->
                <ods-adv-table
                    data="moyennedata"
                    sticky-header="true"
                    columns-options="{
                                                                        mois: {
                                                                        label: 'Mois'
                                                                        },
                                                                        vit_moyenne: {
                                                                        label: 'Vitesse moyenne [m/s]',
                                                                        decimals: 2
                                                                        },
                                                                        vit_moyenne_kmh: {
                                                                        label: 'Vitesse moyenne [km/h]',
                                                                        decimals: 2
                                                                        },
                                                                        disp_data: {
                                                                        label: 'Disponibilité des données [%]',
                                                                        decimals: 1
                                                                        },
                                                                        temp_moyenne: {
                                                                        label: 'Température moyenne [°C]',
                                                                        decimals: 1
                                                                        },
                                                                        productible_moyen: {
                                                                        label: 'Productible [kWh]',
                                                                        decimals: 0
                                                                        }
                                                                        }"
                >
                </ods-adv-table>
            </div>
        </div>
    </div>
</div>
    <!-- fin Table-->


  <div class="descriptionfirst-attention">
    <p class="description-text">
      <b> Attention! </b>
      Si la période sélectionnée dépasse 30 jours, l'échelle de temps sera en jours ; sinon, elle sera en heures.
    </p>
  </div>

  <!--vitesse du vent - description -->
  <div class="row">
    <div class="description">
      {{show_150m_p = (date_fin_150p == NULL && obj.to >= date_150p)
                || ((date_fin_150p != NULL) && (obj.to >= date_150p) && (obj.from <= date_fin_150p)) ;""}}
      <div class="col-sm-10">
        <h2 class="description-title-first">
          <div ng-if="show_150m_p">Evolution de la vitesse moyenne du vent à 150, 99, 80 et 60 mètres</div>
          <div ng-if="!show_150m_p">Evolution de la vitesse moyenne du vent à 99, 80 et 60 mètres</div>
        </h2>
        <p class="description-text"></p>
        <div ng-if="show_150m_p">Vitesse du vent mesurée à 4 hauteurs différentes et moyennée sur une heure (resp. un jour si le période considérée est supérieure à un mois) grâce à un LiDAR (150 mètres), un anémomètre ultrasonique 3D (99 mètres) et des anémomètres Thies First Class (80 et 60 mètres) certifiés selon IEC 61400-12-1 (2005-1).</div>
        <div ng-if="!show_150m_p">Vitesse du vent mesurée à 3 hauteurs différentes et moyennée sur une heure (resp. un jour si le période considérée est supérieure à un mois) grâce à un anémomètre ultrasonique 3D (99 mètres) et des anémomètres Thies First Class (80 et 60 mètres) certifiés selon IEC 61400-12-1 (2005-1).</div>
      </div>
    </div>
    <div class="col-sm-2">
      <!-- Ajout de text-end pour aligner le bouton à droite et réduit la largeur -->
      <button
        class="btn"
        ng-click="speed_chart = speed_chart == 'ms' ? 'kmh' : 'ms'"
      >
        Convertir en
        {{ speed_chart === "ms" ? "Km/h" : "m/s" }}
        
      </button>
    </div>
  </div>
  <!-- vitesse de vent - chart -->
  <div class="row">
    {{speed_value = (speed_chart == "ms") ? 1 : 3.6 ; ""}}
    {{chart_150 = show_150m_p ? "ff_150_lidar_avg" : ""; ""}}
    <ods-chart
      display-legend="true"
      label-x=""
      single-y-axis="true"
      single-y-axis-label="Vitesse moyenne du vent"
      scientific-display="false"
      align-month="true"
      class="no-bg"
    >
      <!-- Query for 150m data using filtered context -->
      <ods-chart-query
        context="eolienperiodique150m"
        field-x="timestamp"
        maxpoints="0"
        timescale="{{ period }}"
      >
        <ods-chart-serie
          expression-y="{{ chart_150 }}"
          multiplier="{{ speed_value }}"
          chart-type="line"
          function-y="AVG"
          color="#203957"
          scientific-display="true"
          label-y="Vitesse du vent à 150m [{{ speed_chart }}]"
        >
        </ods-chart-serie>
      </ods-chart-query>

      <!-- Query for all other heights using regular context -->
      <ods-chart-query
        context="eolienperiodique"
        field-x="timestamp"
        maxpoints="0"
        timescale="{{ period }}"
      >
        <ods-chart-serie
          expression-y="ff_top_sonic_max"
          multiplier="{{ speed_value }}"
          chart-type="scatter"
          function-y="MAX"
          color="#376092"
          scientific-display="true"
          label-y="Vitesse du vent maximale à 99m [{{ speed_chart }}]"
        >
        </ods-chart-serie>
        <ods-chart-serie
          expression-y="ff_top_sonic_avg"
          multiplier="{{ speed_value }}"
          chart-type="line"
          function-y="AVG"
          color="#376092"
          scientific-display="true"
          label-y="Vitesse du vent moyenne à 99m [{{ speed_chart }}]"
        >
        </ods-chart-serie>
        <ods-chart-serie
          expression-y="ff_80_thies_avg"
          multiplier="{{ speed_value }}"
          chart-type="line"
          function-y="AVG"
          color="#558ed5"
          scientific-display="true"
          label-y="Vitesse du vent à 80m [{{ speed_chart }}]"
        >
        </ods-chart-serie>
        <ods-chart-serie
          expression-y="ff_60_thies_avg"
          multiplier="{{ speed_value }}"
          chart-type="line"
          function-y="AVG"
          color="#c6d9f1"
          scientific-display="true"
          label-y="Vitesse du vent à 60m [{{ speed_chart }}]"
        >
        </ods-chart-serie>
      </ods-chart-query>
    </ods-chart>
  </div>
  <!-- Fin vitesse du vent -->

  <!-- menages - description -->
  <div class="row">
    <div class="description">
      <h2 class="description-title">Couverture quotidienne de la consommation des ménages</h2>
      <p class="description-text">
        Estimation du nombre de ménages dont le besoin quotidien en électricité serait couvert grâce à l'énergie qu'une éolienne de type
        <a href="https://www.enercon.de/en/turbines/e-138-ep3" target="_blank">
          Enercon E-138
        </a>
        aurait produite
      </p>
    </div>
  </div>
  <!-- menages - chart -->
  <div class="row">
    <ods-chart
      single-y-axis="true"
      single-y-axis-label="Nombre de ménages couverts quotidienement*"
      display-legend="true"
      label-x=""
      scientific-display="false"
      align-month="true"
      class="no-bg large-chart-series"
    >
      <ods-chart-query
        context="eolienperiodique"
        field-x="timestamp"
        maxpoints="0"
        timescale="day"
      >
        <ods-chart-serie
          expression-y="productible"
          multiplier="0.08111"
          chart-type="column"
          function-y="SUM"
          label-y="Nombre de ménages dont le besoin quotidien en électricité serait couvert"
          color="#376092"
          display-values="false"
          display-stack-values="false"
          scientific-display="false"
          color-thresholds="[]"
        >
        </ods-chart-serie>
        <ods-chart-serie
          expression-y="{{ nb_menages_commune }}"
          chart-type="spline"
          function-y="CONSTANT"
          label-y="Nombre de logements dans la commune de  {{ info_commune }} {{
            nb_menages_commune
          }}  (Source: Service de la Statistique et de la Donnée)"
          color="#64cc41"
          scientific-display="false"
        >
        </ods-chart-serie>
        <ods-chart-serie
          expression-y="{{ nb_menages_perimeter }}"
          chart-type="line"
          function-y="CONSTANT"
          label-y="Nombre de logements situés dans les communes du périmètre  {{ info_perimeter }} {{
            nb_menages_perimeter
          }}  (Source: Service de la Statistique et de la Donnée)"
          color="#e3be2b"
          display-units="false"
          scientific-display="true"
        >
        </ods-chart-serie>
      </ods-chart-query>
    </ods-chart>
  </div>
  <div>* Estimation de la consommation quotidienne d'un ménage-type suisse selon profil de consommation H4 (définition ElCom): 4500 kWh/an</div>
  <!-- Fin menages -->

  <!--production - description -->
  <div class="row">
    <div class="description">
      <h2 class="description-title">Estimation de la puissance moyenne</h2>
      <p class="description-text">
        Calcul de la puissance moyenne qu’une éolienne de type
        <a href="https://www.enercon.de/en/turbines/e-138-ep3" target="_blank">
          Enercon E-138
        </a>
        aurait produite grâce aux vitesses de vent mesurées à une hauteur de 100 mètres.
      </p>
    </div>
  </div>
  <!-- production - chart -->
  <div class="row">
    <ods-chart
      display-legend="true"
      label-x=""
      single-y-axis="true"
      single-y-axis-label="Puissance moyennée [kW]"
      scientific-display="false"
      align-month="true"
      class="no-bg"
      max="4500"
      step="500"
    >
      <ods-chart-query
        context="eolienperiodique"
        field-x="timestamp"
        maxpoints="0"
        timescale="{{ period }}"
      >
        <ods-chart-serie
          chart-type="line"
          function-y="AVG"
          expression-y="power"
          color="#376092"
          label-y="Puissance moyennée [kW]"
        ></ods-chart-serie>
      </ods-chart-query>
    </ods-chart>
  </div>
  <!-- Fin production -->

  <!-- production quotidienne description -->
  <div class="row">
    <div class="description">
      <h2 class="description-title">Estimation du productible éolien quotidien</h2>
      <p class="description-text">
        Calcul de l’énergie qu’une éolienne de type
        <a href="https://www.enercon.de/en/turbines/e-138-ep3" target="_blank">
          Enercon E-138
        </a>
        aurait produite en un jour grâce aux vitesses de vent mesurées à une hauteur de 100 mètres.
      </p>
    </div>
  </div>
  <!-- production quotidienne - chart -->
  <div class="row">
    <ods-chart
      display-legend="true"
      label-x=""
      scientific-display="false"
      align-month="true"
      class="no-bg"
    >
      <ods-chart-query
        context="eolienperiodique"
        field-x="timestamp"
        maxpoints="0"
        timescale="day"
      >
        <ods-chart-serie
          expression-y="productible"
          chart-type="column"
          function-y="SUM"
          color="#376092"
          label-y="Productible quotidien estimé [kWh]"
        >
        </ods-chart-serie>
      </ods-chart-query>
    </ods-chart>
  </div>
  <!-- Fin production quotidienne -->

  <!-- temperature - description -->
  <div class="row">
    <div class="description">
      <h2 class="description-title">Température et humidité relative moyennes</h2>
      <p class="description-text">Mesure de la température et humidité par capteur Rotronic moyennée.</p>
    </div>
  </div>
  <!-- temperature - chart -->
  <div class="row">
    <ods-chart
      scientific-display="false"
      align-month="true"
      label-x=""
      class="no-bg"
    >
      <ods-chart-query
        context="eolienperiodique"
        field-x="timestamp"
        maxpoints="0"
        timescale="{{ period }}"
      >
        <ods-chart-serie
          chart-type="line"
          function-y="AVG"
          expression-y="tt_99_avg"
          color="#77933c"
          label-y="Température moyennée [°C]"
        ></ods-chart-serie>
        <ods-chart-serie
          chart-type="line"
          function-y="AVG"
          expression-y="rh_99_avg"
          color="#558ed5"
          label-y="Humidité relative moyennée [%]"
        ></ods-chart-serie>
      </ods-chart-query>
    </ods-chart>
  </div>
  <!-- Fin temperature -->

  <!-- direction du vent - description -->
  <div class="row">
    <div class="description">
      <h2 class="description-title">Direction du vent moyenne</h2>
      <p class="description-text">Direction du vent mesurée par un anémomètre ultrasonique 3D (0°: Nord, 90°: Est, 180°: Sud, 270°: Ouest).</p>
    </div>
  </div>

  <!-- direction du vent - chart -->
  <div class="row">
    <ods-chart
      scientific-display="false"
      align-month="true"
      class="no-bg"
      label-x=""
      single-y-axis="true"
      single-y-axis-label="Direction du vent moyennée [°]"
      display-legend="true"
      max="360"
      step="45"
    >
      <ods-chart-query
        context="eolienperiodique"
        field-x="timestamp"
        maxpoints="0"
        timescale="{{ period }}"
      >
        <ods-chart-serie
          expression-y="360"
          chart-type="area"
          function-y="CONSTANT"
          color="#edede9"
          scientific-display="true"
          label-y="Nord"
        ></ods-chart-serie>
        <ods-chart-serie
          expression-y="315"
          chart-type="area"
          function-y="CONSTANT"
          color="#d6ccc2"
          scientific-display="true"
          label-y="Ouest"
        ></ods-chart-serie>
        <ods-chart-serie
          expression-y="225"
          chart-type="area"
          function-y="CONSTANT"
          color="#f5ebe0"
          scientific-display="true"
          label-y="Sud"
        ></ods-chart-serie>
        <ods-chart-serie
          expression-y="135"
          chart-type="area"
          function-y="CONSTANT"
          color="#e3d5ca"
          scientific-display="true"
          label-y="Est"
        ></ods-chart-serie>
        <ods-chart-serie
          expression-y="45"
          chart-type="area"
          function-y="CONSTANT"
          color="#edede9"
          scientific-display="true"
          label-y="Nord"
        ></ods-chart-serie>
        <ods-chart-serie
          chart-type="scatter"
          function-y="AVG"
          expression-y="dd_top_sonic_avg"
          color="#376092"
          label-y="Direction du vent moyennée [°]"
        ></ods-chart-serie>
      </ods-chart-query>
    </ods-chart>
  </div>
  <!-- Fin direction -->

  <!-- ROSE DE VENTS -->
  <!-- Polaire direction vent -->
<div class="row">
    <div class="description">
        <h2 class="description-title">
            
        </h2>
        <p class="description-text">
            
        </p>
        <p class="description-text">
            
        </p>
    </div>
</div>

<div class="row">
    <ods-chart
        scientific-display="false"
        align-month="true"
        class="no-bg rose-de-vents"
        single-y-axis="true"
    >
        <ods-chart-query
            context="rosedesvents"
            field-x="direction_label"
            maxpoints="0"
            sort="x"
            stacked="normal"
            reverse-stacks="false"
        >
            <ods-chart-serie
                chart-type="polar"
                function-y="SUM"
                expression-y="8_m_s"
                color="#e41a1c"
                label-y=""
            ></ods-chart-serie>
            <ods-chart-serie
                chart-type="polar"
                function-y="SUM"
                expression-y="4_8_m_s"
                color="#377eb8"
                label-y=""
            ></ods-chart-serie>
            <ods-chart-serie
                chart-type="polar"
                function-y="SUM"
                expression-y="0_4_m_s"
                color="#4eaf4a"
                label-y=""
            ></ods-chart-serie>
        </ods-chart-query>
    </ods-chart>
</div>
<!-- Fin Polaire direction vent -->

</div>

            </div>
        </div>
    </div>
    <div class="logo_soutient">
        <a href="https://www.suisseenergie.ch/" target="_blank">
            <img
                src="/assets/theme_image/ECH_Unterstuetz_1zeilig_FR_RGB-removebg-preview.png"
                alt="logo"
                style="width: 30%; height: auto; border-radius: 10px"
            />
        </a>
    </div>
</ods-dataset-context>
