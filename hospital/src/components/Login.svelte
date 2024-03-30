<script>
    import {FloatingLabelInput, Helper} from 'flowbite-svelte';
    import {Checkbox} from 'flowbite-svelte';
    import {Button} from 'flowbite-svelte';

</script>

<div class="container m-auto flex h-screen w-2/3 items-center">
    <div class="w-1/2 px-4">
            <img class="w=full" src="logocopy.png" alt="MEDI CARE logo"/>
    </div>
    
        <div class="w-1/2 px-4">
            <h1 class="mb-4 text-xl font-bold">Login</h1>
           
            <FloatingLabelInput style="filled" id="floating_filled" type="text">Email Address</FloatingLabelInput> 

            <FloatingLabelInput style="filled" id="floating_filled" type="password">Password</FloatingLabelInput>
            <p>It must be a combination of minimum 8 letters, and symbols</p> 

            <FloatingLabelInput style="filled" id="floating_filled" type="password">Confirm Password</FloatingLabelInput>
            <p>It must be a combination of minimum 8 letters, and symbols</p>    

              <div class="my-4 flex">
                <div class="w-1/2">
                    <Checkbox checked>Remember Me</Checkbox>
                </div>
                 <div class="w-1/2 text-right">
                        <a href="/forgot-password">Forgot Password?</a>
                </div>
            </div>
            <Button class="w-full">Login</Button>
            
            <p class="mt-4">No account yet? <a href="/register" class= "font-semibold-text-primary-400">Sign up</a>
            </p>

        
        </div>

 </div>   
    

