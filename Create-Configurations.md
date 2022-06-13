## Create A Single Configuration

ELDependenci using ORM to create the configuration, (no more getType)!

```yaml
name: "hello world"
number: 12
bool: true
box:
  name: "box abc"
  size: 20
  color: RED
```

can be mapped with

```java
@Resource(locate = "config.yml") // locate your file
public class TestConfig extends Configuration {
    public String name;
    public int number;
    public boolean bool;
    public Box box;

    public static class Box {
        public String name;
        public int size;
        public ChatColor color;
   }
}
```

then, register in your main class:

```java
    @Override
    public void bindServices(ServiceCollection serviceCollection) {
        serviceCollection.addConfiguration(TestConfig.class); // register config
    }
```

### How to get it?

you can inject it into any of your commands, listeners, or any registered singleton and services

examples:

```java
@Commander(
        name = "edit",
        description = "config edit command"
)
public class TestConfigEditCommand  implements CommandNode {

    private final Random random = new Random();

    @Inject //inject
    private TestConfig config;

    @Override
    public void execute(CommandSender commandSender) {
        config.bool = random.nextBoolean();
        config.name = UUID.randomUUID().toString();
        config.number = random.nextInt();
        config.box = new TestConfig.Box();
        config.box.color = ChatColor.values()[random.nextInt(ChatColor.values().length)];
        config.box.name = UUID.randomUUID().toString()+" box";
        config.box.size = random.nextInt();

        try {
            config.getController().save();
            commandSender.sendMessage("save completed");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

```java
public class TestListeners implements Listener {

    @Inject //inject!
    private TestConfig config;

    @EventHandler
    public void onPlayerChat(AsyncPlayerChatEvent e) {
        if (e.getMessage().equals("config")) {
            e.getPlayer().sendMessage(config.toString());
        }
    }
}
```

### Reload Or Save Your Configuration

the config instance will have a `getController()` method, so that you can use the `save()` and `reload()` method.

## Create A Message Configuration

to create a configuration that only contains messages, creates a class, and extends LangConfiguration.

assume you have `lang.yml`
```yaml
prefix: "&a[Plugin]&r"
hello: "&ahello world!"
bye: "&7good bye!"
```

then the class will be like:

```java
@Prefix(path = "prefix")
@Resource(locate = "lang.yml")
public class LangConfig extends LangConfiguration {
}
```

and then register:

```java
    @Override
    public void bindServices(ServiceCollection serviceCollection) {
        serviceCollection.addConfiguration(LangConfig.class);
    }
```

~~still simple~~

### How to use it?

same as you do in config, inject it.

but instead of using those properties, just calling `getLang()`

then you will have those methods

```java
/** 
 * ends with F -> String.format, else, it uses MessageFormat.format
 */
public interface LangController {

    String get(String node);

    String get(String node, Object... args);

    String getF(String node, Object... args);

    String getPure(String node);

    String getPure(String node, Object... args);

    String getPureF(String node, Object... args);

    List<String> getList(String node);

    List<String> getPureList(String node);

    String getPrefix();

}
```

all have been translated color code automatically.

## Create A Group Configuration

assume you have a folder structure like this.

```
YourPlugin/
  |- Books
      |- normal.yml
      |- test.yml
```

then you can do like this

```java
@GroupResource(folder = "Books")
public class Book extends GroupConfiguration {

    public String title;
    public String author;
    public String description;
    public int pages;
    public List<String> contents;

}
```

to copy all resources inside jar into the plugin folder when server starts:

```java
@GroupResource(
     folder = "Books",
     preloads = { "normal", "test" }
)
public class Book extends GroupConfiguration {

    public String title;
    public String author;
    public String description;
    public int pages;
    public List<String> contents;

}
```

the format of the yaml inside that folder must be united:

```yaml
title: "正常的書名"
author: "正常的作者"
description: "真的很正常的一本書"
pages: 666
contents:
    - "這是一本很正常的書本"
    - "為什麼我會說很正常呢"
    - "因為真的很正常"
    - "正常到你察覺不了他的存在"
    - "oh 當你看到這則訊息的時候代表他重載得很正常。"
```

```yaml
title: "測試書本"
author: "愛測試的作者"
description: "這是一本測試的書"
pages: 9999
contents:
    - "測試的重點"
    - "就是必須被測試"
    - "否則就無法測試"
    - "有測試才有實踐"
```


then register like this in main class:

```java
    @Override
    public void bindServices(ServiceCollection serviceCollection) {
        serviceCollection.addGroupConfiguration(Book.class); //register
    }
``` 

### How to use it?

instead of using `@Inject` you need to use `@InjectPool` for the group config.

```java
@Commander(
        name = "check",
        description = "book chceck command"
)
public class TestBookCheckCommand implements CommandNode {

    @InjectPool // 使用 @InjectPool 而不是 @Inject
    private GroupConfig<Book> bookGroupConfig; // 注入

    @CommandArg(order = 0)
    private String book;

    @Override
    public void execute(CommandSender commandSender) {
        Optional<Book> gp = bookGroupConfig.findById(book);
        if (gp.isEmpty()){
            commandSender.sendMessage("book "+book+" is not exist.");
            return;
        }
        var bookContent = gp.get();
        commandSender.sendMessage("id: "+bookContent.getId());
        commandSender.sendMessage("title: "+ bookContent.title);
        commandSender.sendMessage("author: "+bookContent.author);
        commandSender.sendMessage("description: "+bookContent.description);
        commandSender.sendMessage("total pages: "+bookContent.pages);
        commandSender.sendMessage("content: ");
        for (int i = 0; i < bookContent.contents.size(); i++) {
            commandSender.sendMessage(i+1+": "+bookContent.contents.get(i));
        }
    }
}

```

here is the source code for `GroupConfig<T>`

```java
public interface GroupConfig<T extends GroupConfiguration> {

    List<T> findAll();

    List<T> findAll(Predicate<Path> filter);

    Page<T> findAll(PageRequest pageRequest);

    Optional<T> findById(String id);

    void save(T config);

    boolean deleteById(String id);

    long totalSize();

    boolean delete(T config);

    // like reload (clear cache)
    void fetch();

    // like reload (clear cache)
    void fetchById(String id);

}
```



