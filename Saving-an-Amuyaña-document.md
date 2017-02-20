// In ñ.Ñ.class
Gson gson = new GsonBuilder().setPrettyPrinting().create();
Writer writer = new FileWriter(file) {
    gson.toJson(amuyaña, writer);
}