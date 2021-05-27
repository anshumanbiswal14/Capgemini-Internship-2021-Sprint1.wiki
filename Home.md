**Welcome to the Capgemini-Internship-2021-Sprint1 wiki!**

### Day-1
- Overview of PPT.
- Understood the problem statement and designed the project structure.
- Designed the Use-Case Diagram.
- Designed the Sequence Diagram.
- Made few changes to the POJO Class and re-designed the project structure.

### Day-2
- Made few changes to the Service layer and the Repository layer.
- Added the @Entity, @Id, @Column, @OneToMany, @OneToOne, @Temporal(TemporalType.DATE) type of annotations.

### Day-3
- Updated the Repository layer by adding the JPA Repository to all the repositories.
- Added the @Autowired annotations and the @Service annotations.
- Finished the Impl (Implementation) for all the Service layers.
- Added the @OneToOne and @OneToMany annotations for the relationship mapping.
- Used the @Enumerated (@Enumerated(EnumType.STRING)) for the STATUS Enum class.
- Used the optional<> which is used for null pointer exception.

### Day-4
- Error fixing for the service Impl layer.
- Added @Service annotations.
- Added @Transactional annotations.
- Used the @RestController annotations.
- Created controller package with all the REST controller classes.
- Used the @RequestMapping annotations.
- Used the @GetMapping @PostMapping @DeleteMapping @Putmapping to RESTful Controller.
- Used the @Autowired annotation which is used for abstract classes.

### Day-5
- Error fixing for the controller layer.

--------------------------JSON Format for Customer Service REST Controller----------------

{
    "userId": 23,
    "password": "gaurav@123",
    "role": "user",
    "customerName": "Ashwin",
    "mobileNumber": "9045457223",
    "emailId": "bsurya2334@gmail.com",
    "dateOfBirth": "1999-04-11",
    "gender": "Male",
    "nationality": "Indian",
    "aadharNumber": "9747421590",
    "panNumber": "GYTR764521"
}

-----------------------JSON Format for Loan Agreement Service REST Controller----------------

{
    "loanAgreementId": 20210101,
    "loanApplicationId": 94753723
}

-----------------------JSON Format for Finance Verification Service REST Controller----------------

{
    "applicationId": 83,
    "applicationDate": null,
    "customer": null,
    "loanAppliedAmount": 400000,
    "loanApprovedAmount": 0.0,
    "landVerificationApproval": false,
    "financeVerificationApproval": false,
    "adminApproval": false,
    "status": null
}

----------------------------JSON Format for User Service REST Controller----------------

 {
     "userId" : 101,
     "password" : "admin@123",
     "role" : "admin"

 }


----------------------------JSON Format for Land Verification Service REST Controller----------------

{

"userId" : 101,
"password" : "abcs@1345",
"role" : "admin",
"officerName" : "Mr. Amartya",
"officerContact" : "906635421"
}
