## RTKQ 

```javascript
import { createApi , fetchBaseQuery} from "@reduxjs/toolkit/query/react"; 

export const posts = createApi({
    reducerPath: 'posts',
    baseQuery: fetchBaseQuery({
        baseUrl: 'https://dummyjson.com/'
    }),
    endpoints: (build) => ({
        getAllPosts: build.query({
            query: (limit) => (limit ? `posts?limit=${limit}` : `posts`) 
        }),
        getPost: build.query({
            query: (id) => (`posts/${id}`) 
        })
       
    })


}) 


export const {useGetAllPostsQuery, useGetPostQuery} = posts






```