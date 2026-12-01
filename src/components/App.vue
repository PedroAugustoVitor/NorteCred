<script>
import 'bootstrap'

export default {
  data: function () {
    return {
      rates: {
        visaMaster: {
          receivable: [0, 1.0988, 1.1146, 1.1265, 1.1265, 1.1338, 1.1405, 1.1486, 1.1536, 1.1587, 1.1590, 1.1600, 1.1628, 1.2071, 1.2147, 1.2218, 1.2282, 1.2361, 1.2412],
          limit: [0, 0.08991627229705135, 0.102817154136013, 0.11229471815357306, 0.11229471815357306, 0.11801023108131936, 0.12319158263919339, 0.1293748911718614, 0.13314840499306513, 0.13696383878484508, 0.13718723037100955, 0.13793103448275856, 0.14000687994496053, 0.17156822135697125, 0.17675146126615615, 0.18153543951546902, 0.18580035824784236, 0.19100396408057596, 0.1943280696100549]
        },
        eloAmex: {
          receivable: [0, 1.1052, 1.1182, 1.1302, 1.1314, 1.1387, 1.1449, 1.1536, 1.1748, 1.1801, 1.1854, 1.1948, 1.1995, 1.2303, 1.2383, 1.2456, 1.2522, 1.2605, 1.2635],
          limit: [0, 0.09518639160332965, 0.10570559828295478, 0.11520084940718467, 0.11613929644687992, 0.12180556775270046, 0.12656127172678844, 0.13314840499306513, 0.1487912836227443, 0.1526141852385391, 0.15640290197401718, 0.16303983930364918, 0.1663192997082118, 0.18719011623181336, 0.19244125010094482, 0.19717405266538213, 0.20140552627375818, 0.2066640222134073, 0.20854768500197862]
        }
      },
      value: 1000,
      term: 1,
      limit: false,
      cardFlag: false,
      result: {
        willCharge: 0,
        willReceive: 0,
        portion: 0
      }
    }
  },
  mounted() {
    this.process()
  },
  computed: {
    maxTerm: function () {
      const selectedRates = this.cardFlag
          ? this.rates.eloAmex
          : this.rates.visaMaster

      return selectedRates.receivable.length - 1
    }
  },
  methods: {
    process: function () {
      this.term = Math.min(Number(this.term), this.maxTerm)

      const selectedRates = this.cardFlag
          ? this.rates.eloAmex
          : this.rates.visaMaster

      if (this.limit) {
        this.result = {
          willCharge: this.formatter(this.value),
          willReceive: this.formatter(this.value - (this.value * selectedRates.limit[this.term])),
          portion: this.formatter(this.value / this.term)
        }
      } else {
        this.result = {
          willCharge: this.formatter(this.value * selectedRates.receivable[this.term]),
          willReceive: this.formatter(this.value),
          portion: this.formatter((this.value * selectedRates.receivable[this.term]) / this.term)
        }
      }
    },
    formatter: function (e) {
      return Number(e).toLocaleString("pt-BR", {
        style: "currency",
        currency: "BRL"
      })
    },
    copy: function () {
      let flag = this.cardFlag ? 'Elo e Amex' : 'MasterCard e Visa'
      let e = `Simulador NorteCred
Bandeiras consideradas: ${flag}
Será cobrado no cartão: ${this.result.willCharge}.
Você receberá: ${this.result.willReceive}.
Ser${this.term > 1 ? "ão" : "á"} ${this.term} parcela${this.term > 1 ? "s" : ""} de ${this.result.portion}`

      navigator.clipboard.writeText(e)
    }
  }
}
</script>

<template>
  <div class="text-bg-dark">
    <div class="col-6 offset-3">
      <div class="col-4 offset-4 pt-5">
        <img alt="Logo" class="img-fluid" src="../img/logo.png">
      </div>

      <div class="mb-3">
        <label for="exampleFormControlInput1" class="form-label">Valor: </label>
        <input type="number" class="form-control" v-model="value" @change="process">
      </div>

      <div class="col-12">
        <label class="form-label">Número de parcelas: </label>
        <input type="range" class="form-range" min="1" :max="maxTerm" v-model="term" @change="process">
        <h2 class="text-center">{{ term }}</h2>
      </div>

      <div class="form-check form-switch">
        <input class="form-check-input" type="checkbox" role="switch" v-model="limit" @change="process">
        <label class="form-check-label">
          Calcular {{ limit ? "a partir do limite" : "valor à receber" }}
        </label>
      </div>

      <div class="form-check form-switch">
        <input class="form-check-input" type="checkbox" role="switch" v-model="cardFlag" @change="process">
        <label class="form-check-label">
          Bandeira do cartão: {{ cardFlag ? "Elo e Amex" : "MasterCard e Visa" }}
        </label>
      </div>

      <div class="jumbotron">
        <h1 class="display-6">Detalhes da simulação</h1>
        <p class="lead">Bandeiras consideradas: {{ cardFlag ? "Elo e Amex" : "MasterCard e Visa" }}</p>
        <p class="lead">Será cobrado no cartão: {{ result.willCharge }}</p>
        <p class="lead">Você receberá: {{ result.willReceive }}</p>
        <hr class="my-4">
        <p>
          Ser{{ parseInt(term) === 1 ? "á" : "ão" }}
          {{ term }}
          parcela{{ parseInt(term) === 1 ? "" : "s" }}
          de {{ result.portion }}
        </p>
      </div>

      <p class="lead">
        <a class="btn btn-outline-primary btn-lg" role="button" @click="copy">Copiar</a>
      </p>
    </div>
  </div>
</template>

<style scoped>
</style>