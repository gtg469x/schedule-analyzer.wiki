* UserSummary
** include violations here mapping to users
** Include calendar?  Include Set of Shifts -- list might be more appropriate to force ordering.
** Boolean flags for each violation type -- does not need to be persisted

* AbstractViolationWorker needed
** Inject different violation workers for a given user summary
** Each violation has it's own worker
** TaskExecutor can be used to execute on multiple threads
** Unit tests here where it matters most
** Violation enum?
** MultiMap on violations or Violation/Count mapping?

* Hibernate config included in spring context: annotation driven
** HibernateDAOImpl for simple writes/etc
** H2 in memory testing
** Init sql script (hesitate on this, not as important as business logic, but needed for testing)

* User interface... do it
* Add jaxb dependency for marshalling/unmarshalling json on rest calls
* UserService/ShiftServices
** Administrator should be able to add new user
** Select multiple users
** Service can have an ALL option, start/end for employee ids (for batching?)
** individual employees

* UserResource/ShiftResource
* AnalysisResource
* Calendar plugin for jquery???
* Event Model specific for shifts on calendar? Calendar Model of shifts/days?
