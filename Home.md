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


2. Java Object not converted in to json after using com.google.gson api

Solution Provided :- call toString() method on converted json object to make it work 


3. Hibernate Entity classes are not converted into Tables in database even after javax.persistence.Entity annotation is used

Solution Provided:- modify application-context.xml file with annotated class property which contains hibernate database 
configuration for application

reference taken :- http://stackoverflow.com/questions/9756925/why-is-annotatedclasses-needed-if-there-is-entity

<bean id="hibernateSessionFactory" class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">
		<property name="dataSource" ref="dataSource"/>
		<property name="annotatedClasses">
			<list>
			<value>farmfresh.mvc.model.Product</value>		
			</list>			
</bean>

4.Spring security not working
Solution Provided :- <http autoconfig="true"/>

5.File Upload Not Working
working on it





