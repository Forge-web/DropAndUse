<script setup lang="ts">



type users = {name: string};

const usersList:users[] = [
	{
		name: "Forge"
	},
	{
		name: "Spectr"
	},
	{
		name: "Masha123"
	},
]

function search_project_result(search_project: string) {
	let result:users[] = [];
	usersList.forEach(user => {
		if (user.name.includes(search_project)) {
			result.push(user);
		}
		console.log(`LLL: ${search_project}`);
	});
	search_result.value = result;
};

let search_project = ref<string>('');
let search_result = ref();

</script>

<template>
<div class="relative w-full text-white grid grid-cols-1 gap-10 max-md:grid-cols-1 max-md:gap-10">
		
	<div class="w-full">
		<input v-model="search_project" v-on:input="search_project_result(search_project)" class="mb-15 text-warp py-2 px-5 w-full border rounded-sm border-gray-300/50 focus:outline-hidden focus:border-b-green-200 focus:border-0 focus:border-b-2 focus:bg-gray-700/50" placeholder="search project" type="text" />
	</div>

	<p>
		{{ search_project }}
	</p>

	<pre>
		{{ search_result }}
	</pre>

	<NuxtLink class="w-full cursor-pointer justify-self-center" 
		v-if="!search_result"
		v-for="user in usersList" 
		:key="user.name"
		:to="{name: 'u-name', params: {name: user.name}}"
	>
		<div class="mb-5 p-5 border border-green-200 rounded-xl text-center">
			<div class="w-full mb-2">
				<h1>{{ user.name }}</h1>
			</div>
		</div>
	</NuxtLink>


	<NuxtLink class="w-full cursor-pointer justify-self-center" 
		v-else
		v-for="user in search_result" 
	>
		<div class="mb-5 p-5 border border-green-200 rounded-xl text-center">
			<div class="w-full mb-2">
				<h1>{{ user.name }}</h1>
			</div>
		</div>
	</NuxtLink>
	

</div>
</template>