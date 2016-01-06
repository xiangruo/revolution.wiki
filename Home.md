# springMVC +mybatis 
## springMVC @RequestBody注解＋@RequestMapping注解consumes属性的联合使用。主要用于接口的设计 

`@RequestMapping(value = "/json/api", method = RequestMethod.POST, consumes = MediaType.APPLICATION_JSON_VALUE, produces = MediaType.APPLICATION_JSON_VALUE)
	public @ResponseBody ResponseEntity handleJSONRequest(@RequestBody JsonMessageIn body, HttpServletRequest request) {
		logger.info("APiController handleJSONRequest:{}", body.toString());
		return new ResponseEntity<>(body, null, HttpStatus.OK);

	}`

２.springMVC @ControllerAdvice注解的简单使用 
3.redis惊群问题的一个解思路