<template>
<div class="MainBoard">
    <NavBar @SearchData="GetSearchData" />
    <ConnectDB/>
    <AddCity @AllNodesList="GetAllNodes" />
    <path-fainder />
    <GraphBoard :AllNodes=AllNodes :SearchValue=SearchValue />
    <div class="Manu">  
    </div>
</div>
  
</template>

<script>
import AddCity from '@/components/AddCity.vue';
import ConnectDB from '@/components/ConnectDB.vue';
import GraphBoard from '@/components/GraphBoard.vue';
import NavBar from '@/components/NavBar.vue';
import PathFainder from '@/components/PathFainder.vue';

export default {
    components: {
        AddCity,
        ConnectDB,
        GraphBoard,
        NavBar,
        PathFainder
    },
    data(){
        return{
            AllNodes:null,
            SearchValue: "witeczek"
        }
    },
    methods:{
        GetSearchData(Search){
            console.log("Search string: ",Search)
            this.SearchValue = Search
        },
        GetAllNodes(list){
            this.AllNodes = list;
        }
    }
};
</script>

<style>
.close{
    background-color: transparent;
    border: transparent;
}

.MainBoard{
    height: 100vh;
}

</style>