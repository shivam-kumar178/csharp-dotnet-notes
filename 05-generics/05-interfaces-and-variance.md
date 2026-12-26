# 05. Generic interfaces and variance

[Module index](README.md)

## Generic interfaces

~~~csharp
interface IRepository<T>
{
    T GetById(int id);
    void Save(T entity);
}

class EmployeeRepository : IRepository<Employee>
{
    public Employee GetById(int id) => new Employee();
    public void Save(Employee entity) { }
}

IRepository<Employee> repository = new EmployeeRepository();
// repository.Save(new Workflow()); // Invalid, assuming unrelated types
~~~

A reusable contract preserves the entity type. A repository interface is an illustrative pattern, not a recommendation to use repositories everywhere.

## Variance — preliminary discussion, deeper revision PENDING

Assume these classes:

~~~csharp
class Employee { }
class Developer : Employee { }
class Tester : Employee { }
~~~

Normal upcasting works:

~~~csharp
Employee emp = new Developer();

List<Employee> employees = new();
employees.Add(new Developer());
employees.Add(new Tester());
~~~

The list's internal array is Employee[]. It can store references to objects compatible with Employee without creating new base objects or boxing.

~~~mermaid
flowchart TD
    L["List of Employee"] --> A["Employee array"]
    A --> D["Developer instance"]
    A --> T["Tester instance"]
~~~

But this does not compile:

~~~csharp
List<Developer> developers = new();
// List<Employee> employees = developers;
~~~

If the conversion were allowed, the Employee view could insert a Tester into the Developer-only list. The problem is type safety, not ambiguity. The entire generic list type is different from the element type.

### Basic terminology (revisit later)

| Concept | Direction for reference-type arguments |
| --- | --- |
| Invariance | Neither conversion follows from the type-argument relationship alone |
| Covariance (out) | Producer of Derived -> producer of Base |
| Contravariance (in) | Consumer of Base -> consumer of Derived |

~~~csharp
interface IProducer<out T>
{
    T Get();
}

interface IConsumer<in T>
{
    void Process(T value);
}
~~~

Variance annotations apply to interface and delegate type parameters, not generic class type parameters. Variance conversions rely on compatible reference types. These declarations are a simplified producer/consumer example, not the complete variance-safety rules.

Unlike method-parameter in/out (readonly reference and output reference), generic in/out control variance.

### Resume later

- [ ] Work through covariance with a real producer and IEnumerable.
- [ ] Understand contravariance with a concrete consumer.
- [ ] Explain why variance is safe in the respective directions.
- [ ] Cover variance restrictions, value types and practical interfaces/delegates.
- [ ] Revisit examples after collection interfaces and delegates.

Do not mark variance mastered yet.
