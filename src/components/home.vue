<template>
    <div class="container">
        <h1>楓幣匯率計算機</h1>
        <hr/>

        <div class="box">
            <h2>匯率</h2>
            <label>1E楓幣 => 楓點：</label>
            <input v-model="rate" type="number" inputmode="numeric"/>
        </div>
        <hr/>

        <div class="box">
            <h2>計算</h2>
            
            <div class="box">
                <h3>楓幣 => 楓點 | {{ rate }}</h3>
                <label>E楓幣：</label>
                <input v-model="coin" type="number" inputmode="numeric"/>
                <p>{{ coinInFiat }} 楓點</p>
            </div>

            <div class="box">
                <h3>楓點 => 楓幣 | {{ rateInverse }}</h3>
                <label>楓點：</label>
                <input v-model="point" type="number" inputmode="numeric"/>
                <p>{{ pointInCoin }} E楓幣</p>
            </div>
        </div>

    </div>

</template>

<script setup>
    import { ref, computed } from 'vue'
    let rate  = ref(0)  
    let coin = ref(0)
    let point = ref(0)

    
    let rateInverse = computed(() => {
        if (!rate.value) return '0'
        return (1/rate.value).toFixed(3)
    })

    let coinInFiat = computed(() => {
        return coin.value*rate.value
    })
    let pointInCoin = computed(() => {
        if (!rate.value) return '0'
        return (point.value/rate.value).toFixed(3)
    })

</script>

<style scoped>
    *{
        padding:0;
        margin: 0;
    }
    .container{
        max-width: 800px;
        margin: 2rem auto;
        padding: 1.5rem;
        line-height: 5em;
    }
    .box{
        line-height: 2em;
        margin: 2em;
    }
    input{
        width: 3em;
        height: 1.4em;
        padding: 0 1em;
        font-size: 16px;
        border-radius: 6px;
    }



</style>