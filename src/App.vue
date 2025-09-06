<template>
<h1>{{ welcome }}</h1>
<img v-bind:src="picture" v-bind:width="size" v-bind:height="size" class="img"/>
<h1>FullName: {{ fullname }}</h1>
<h2>Age: {{ calculateAge(birthday) }} ปี</h2>
<h2>วันเกิด: {{ birthday }}</h2>
<h2>ตำแหน่งงาน:{{ position }}</h2>
<h2>ที่อยู่:<span v-html="address"></span></h2>
<h2>Social:<a v-bind:href="link" target="_blank">Facebook</a></h2>


</template>

<script>

export default {
  name: 'App',
    data() {
    return {
    welcome:"Firts time to vue.js",
    fullname: " Kanthachart Kopimai",
    birthday: "18/11/2548",
    position: "Programmer",
    address: "<b><i>Nongjok Bangkok, Thailand</i></b>",
    picture:"https://i.pinimg.com/736x/a0/8a/c9/a08ac917e0d633d327a5ba4d8066d27f.jpg",
    size:200,
    link:"https://www.facebook.com/akasu.kaze/"

    };
  },
   methods: {
    calculateAge(birthday){
      const [day, month, year] = birthday.split('/').map(Number);
      const birthDate = new Date(year-543, month , day);
      const today = new Date();
      let age = today.getFullYear() - birthDate.getFullYear();
      const monthDiff = today.getMonth() - birthDate.getMonth();
      if (monthDiff < 0 || (monthDiff === 0 && today.getDate() < birthDate.getDate())) {
        age--;
      }
      return age;
    }
  }  
}

 
</script>

<style>
  .img{
    border-radius: 50%;
  }
</style>

<!-- <template>
  <h1>{{ welcome }}</h1>
  <h1>{{ message }}</h1>
  <h2>จำนวน{{ value1 }}</h2>
  <button @click="onClickAdd">value1</button>

  <h2>จำนวน{{ value2 }}</h2>
  <button @click="onClickAdd2">value2</button>
  <h2>Plus:{{ sum }}</h2>
  <button @click="sumAll">Plus</button>
</template>

<script>
import { random } from 'lodash';



export default {
  name: 'App',
    data() {
    return {
      welcome:"Firts time to vue",
      message: " Kanthachart Kopimai",
      value1: 0,
      value2: 0,
      sum:0

    };
  },
   methods: {
      onClickAdd() {
      this.value1 = Math.ceil(random(1,100));
    },
    onClickAdd2() {
      this.value2 = Math.ceil(random(1,100));
    },
    sumAll(){
      this.sum = this.value1 + this.value2;
      return this.sum;
    }
  }  
}
 
</script>

<style>

</style> -->

