    [error] a.a.ActorSystemImpl - Uncaught fatal error from thread [application-akka.actor.default-dispatcher-8]       shutting down ActorSystem [application]
    java.lang.NoSuchMethodError: play.api.PlayConfig.getOptional(Ljava/lang/String;Lplay/api/ConfigLoader;)Lscala/Option;
        at play.api.libs.mailer.CommonsMailer.instance$lzycompute(MailerPlugin.scala:92)
        at play.api.libs.mailer.CommonsMailer.instance(MailerPlugin.scala:88)
        at play.api.libs.mailer.CommonsMailer.send(MailerPlugin.scala:109)
        at play.api.libs.mailer.MailerClient$class.send(MailerPlugin.scala:44)
        at play.api.libs.mailer.CommonsMailer.send(MailerPlugin.scala:83)
        at models.utils.Mail$EnvelopJob.run(Mail.java:104)
        at akka.dispatch.TaskInvocation.run(AbstractDispatcher.scala:39)
        at akka.dispatch.ForkJoinExecutorConfigurator$AkkaForkJoinTask.exec(AbstractDispatcher.scala:405)
        at scala.concurrent.forkjoin.ForkJoinTask.doExec(ForkJoinTask.java:260)
        at scala.concurrent.forkjoin.ForkJoinPool$WorkQueue.runTask(ForkJoinPool.java:1339)
    [info] application - Shutting down connection pool.

The above error was solved by the stackoverflow page link 
    http://stackoverflow.com/questions/35978910/fatal-exception-mailerclient-play-2-5
