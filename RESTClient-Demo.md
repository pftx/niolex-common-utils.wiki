# Add dependency.

Add this maven dependency into your pom:
```xml
<dependency>
    <groupId>io.github.pftx</groupId>
    <artifactId>commons-core</artifactId>
    <version>3.0.2</version>
</dependency>
```

# Show me the codes.

The following code try to list contributors of the niolex-common-utils project and the google guava project. The definition of Contributor is ignored here.
```Java
public static void main(String[] args) throws NetException, IOException {
    RESTClient client = new RESTClient("https://api.github.com", "utf8");
    TypeReference<List<Contributor>> typeRef = new TypeReference<List<Contributor>>() {};

    RESTResult<List<Contributor>> res = client.get("/repos/pftx/niolex-common-utils/contributors", typeRef, null);
    List<Contributor> response = res.getResponse();

    System.out.println("The contributors of niolex-common-utils:");
    System.out.println(BeanUtil.toString(response));

    res = client.get("/repos/google/guava/contributors", typeRef, null);
    response = res.getResponse();

    System.out.println("The contributors of guava:");
    System.out.println(BeanUtil.toString(response));
}
```

# See the source.

[Click Here to see the above source code.](https://github.com/pftx/niolex-common-utils/blob/master/commons-demo/src/main/java/org/apache/niolex/commons/net/RESTClientDemo.java)