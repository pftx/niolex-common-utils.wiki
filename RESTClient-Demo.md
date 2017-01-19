# Add dependency.


# Show me the codes.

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

# See the source.

[Click]()