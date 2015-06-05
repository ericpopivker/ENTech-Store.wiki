## Requirements
* Should be able to mock queries to DB to allow for proper unit testing
* Query should return disconnected Entities/Projections, so making changes to them shouldn't affect DB
* No Lazy Loading
* Should be possible to Optimize query by splitting it into several EF statements on different entities
* Query reuse should be limited, and developer should always try to optimize query for specific case instead of trying to reuse Find query for everything
* Use Expressions or another way to handle common conditons

## Proof Of Concept

* ProductFindCommand

Filter by: Name

Sort by: Name, CreatedAt

* ProductGetByIdCommand


* OrderFindCommand
    
Filter by: FromSubmittedAt, ToSubmittedAt, CustomerName

Sort by: SubmittedAt, Total, CustomerFirstName, CustomerLastName

* Use queries in some validators like StoreIdExists...


## Current Implementation 

Queries are incapsulated using query objects to make unit testing easier

	public class CmsFindContentBlocksCommand: InternalCommandBase<IUnitOfWork, CmsFindContentBlocksRequest, CmsFindContentBlocksResponse>
	{
		public CmsFindContentBlocksCommand(IUnitOfWork unitOfWork)
			: base(unitOfWork)
		{
		}

		protected override void Execute()
		{
			var query = new ContentBlockFindQuery();
			var results = UnitOfWork.Query(query, null);
			Response.Items = results.ToArray();
		}
	}


	public class ContentBlockFindQuery : IQuery<ContentBlockFindQuery.Criteria, IEnumerable<ContentBlockDto>>
	{
		public class Criteria : IQueryCriteria
		{
			
		}

		public IEnumerable<ContentBlockDto> Execute(IDbContext dbContext, Criteria criteria)
		{
			var items = dbContext.ContentBlocks.Where(cb => !cb.IsDeleted).ToList();

			return items.Select(Mapper.Map<ContentBlock, ContentBlockDto>);
		}
	}
