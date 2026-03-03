<template>
  <div>
    <!-- <input v-model="protocol" />
    <input v-model="host" />
    <input v-model="port" />
    <input v-model="username" />
    <input v-model="password" /> -->
  </div>
</template>

<script>
export default {
name: 'ConnectView',
  data() {
    return {
        protocol: 'bolt',
        host: 'localhost',
        port: 7687,
        username: 'neo4j',
        password: 'adminadmin'
    };
  },
  mounted(){
    this.connect();
  },
  methods:{
        connect() {
            return this.$neo4j.connect(this.protocol, this.host, this.port, this.username, this.password)
                .then(driver => {
                    console.log("Connecting!!! ",driver)
                    this.driver();
                },err => {
                    console.log(err);
                });
        },
        driver() {
            return this.$neo4j.getDriver()
        },
  }
};
</script>

<style>
</style>