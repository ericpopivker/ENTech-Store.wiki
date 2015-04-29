## Unit of Work

UnitOfWork is setup in ExternalCommand and then injected in all Internal Services that need it.

UnitOfWork encapsulates DbCOntext and has methods to Add/Update/Delete entities, Query and SaveChanges.

## Queries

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
