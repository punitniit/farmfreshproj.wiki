1. Spring form does not bind the values with model in the controller 

Solution Provided by taking reference link:- http://www.baeldung.com/spring-mvc-form-tutorial

@RequestMapping("/adminpage")
	public String adminPage(@ModelAttribute("product") Product product,Model model) {
		model.addAttribute("product", new Product());		 
		return "admin";
	}
	
    @RequestMapping(value = "/saveproduct", method = RequestMethod.POST)
    public String saveProduct(@Valid @ModelAttribute("product") Product product,BindingResult result, ModelMap model) {
    	
    	if(result.hasErrors()){
    		
    		ArrayList<Product> p= (ArrayList<Product>) pservice.getAllProducts();
			Gson gson=new Gson();
			String json=gson.toJson(p);
			System.out.println("ajson: "+json);
			model.addAttribute("list",json);
    		return "admin";    	
    }
