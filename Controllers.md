controller method in symfony returns \Symfony\Component\HttpFoundation\Response objects

For specifying routes: 
The correct way to add the Route class in Symfony when using attributes is use Symfony\Component\Routing\Attribute\Route;. This allows you to use the #[Route()] attribute above your controller methods.